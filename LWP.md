## Light-Weight Process
------------------  
  
.   
  
### Process & Thread
- Process  
(1) 프로그램을 실행시키는 격리 단위  
(2) 프로그램을 실행시키는데 필요한 자원(code, text, heap, stack, etc..)을 갖고있다.  
- Thread  
(1) 프로세스와 마찬가지로 프로그램을 실행하지만, 프로세스 안에 포함되어있다.  
(2) 프로세스와 가상메모리 주소와 자원(heap, code, text)을 공유하지만 개별적인 stack (kernel,user) 영역을 갖는다.  
(3) 쓰레드 또한 프로그램을 실행시키므로 OS의 Schedule 대상이된다.  
  
.   
  
### POSIX Thread (aka. Pthread)  

```c
int pthread_create(pthread_t *thread, const pthread_attr_t *attr, void *(*start_routine)(void *),void *arg);
int pthread_join(pthread_t thread, void **ret_val);
void pthread_exit(void *ret_val);
```
- Create : 프로세스 내에 새로운 Thread를 할당하고, Thread 만의 독립된 실행 흐름(start_routine)을 갖게된다. (process의 fork, exec)
- Join : create에서 할당받은 고유한 thread_id를 갖고있으며 exit을 실행한 Thread의 자원을 회수한다. (process의 wait)
- Exit : Thread가 프로세스와 독립된 실행흐름을 끝마치고 Zombie 상태로 남아,
            더 이상 Schedule 되지 않고 Main_thread가 자원을 회수할 때 까지 대기상태에 있게된다. (process의 exit)  

### Basic Design of LWP Operation in xv6  

- Create : allocproc을 통해 프로세스와 비슷한 틀을 잡아주고 create를 호출한 프로세스의 pgdir을 복사해줌으로써 같은 Address space를 공유하도록 한다.  
                 또한 allocuvm을 통해 프로세스 가상 메모리 내에 Thread stack을 할당하며 arg로 받은 인자의 주소값을 저장한다.  
.  
- Join : thread 인자로 받은 tid값과 같으며 좀비 상태의 Thread가 존재하면 stack 메모리 영역을 해제하는 등 자원 회수 작업을 진행한다.  
             만약 tid값을 가진 Thread가 없다면 오류를 반환하고 tid값을 가졌지만 아직 zombie 상태가 아니라면 sleep을 호출한다.  
.  
- Exit : retval에 실행 결과를 담고 상태를 zombie로 전환한 후 자신을 호출한 프로세스(main_thread)를 깨운다.  

**Proc Structure**
```c
struct proc{
     struct proc *parent  // if thread, this will point the master thread(parent thread or process)
     ...
     thread tid;                  // Unique Thread_id
     struct proc* caller;   // Pointing master thread || if master_thread, point itself
     void* retval;              // temporary save the return value
};
```

**Interaction with system calls**  
1. Fork  
     - fork 시스템 콜을 호출한 대상이 프로세스든 스레드이든 간에, 결과는 프로세스가 나와야 한다.  
     - 따라서 자식 프로세스가 정상적으로 sbrk 및 thread_create 시스템 콜을 호출하여 새로운 스택이나 힙 영역을 할당 받기 위해서는 부모 프로세스 sz 값의 최대값을 받아야한다.  
     - 여기서 thread_create와 thread_join으로 인해 스레드에게 할당되었던 페이지(Stack)가 해제 될 경우 페이지에 빈 공간이 생기게 되며, copyuvm 시빈공간에 대한 예외처리를 해줘야만 한다. 
     ( 메모리에 [Heap Stack Code Thread Thread Heap] 순서대로 메모리가 할당 되어있다고 가정하면, 스레드가 회수된 후의 상태는
       [Heap Stack Code * * Heap] 상태이며 빈공간이 발생한다. )  
     - 스레드 또한 프로세스의 부모가 될 수 있으며 자식 프로세스가 종료 되기 전에 부모 스레드가 종료된다면 initproc에서 자식 프로세스를 회수하며 zombie 가 발생한다.  

2. Sbrk
![스크린샷_2019-06-02_오후_10.23.06](/uploads/99c6354ac6a8b7daa5950a82782d1350/스크린샷_2019-06-02_오후_10.23.06.png)
     - 모든 Thread는 자신의 Stack 영역 할당 해제를 위해 사이즈 변수를 갖고 있으며 한 번 결정된 후 변하지 않는다.  
     - 따라서 그냥 Sbrk를 호출 할 경우 Thread->sz 를 기준으로 메모리가 할당되므로 메모리 침범이 일어날 수 있다.  
     - 그러므로 프로세스의 사이즈 변수를 참조하여 메모리 할당 및 반환을 해줘야만 한다.  

3. Pipe
![스크린샷_2019-06-02_오후_10.30.55](/uploads/0350c103995981d6cdb3cf21be9e65e0/스크린샷_2019-06-02_오후_10.30.55.png)
     - Pipe란 부모프로세스와 자식프로세스가 같은 파일 디스크립터를 공유하므로써 통신할 수 있는 시스템 콜이다.  
     - 따라서 스레드 또한 프로세스의 파일 디스크립터를 복사해 온다면 부모 프로세스와 통신하는 내용을 받아 볼 수 있다.  

4. Sleep
     - kill 또는 exit을 실행 시 SLEEPING 상태의 프로세스 또는 스레드를 RUNNABLE 상태로 해주고 killed = 1 을 해줌으로써 Sleep 상태여도 종료 될 수 있게 구현하였다.  

5. Kill
    - 인자로 받은 pid값과 일치하는 모든 프로세스 및 스레드의 killed를 1로 바꿔주고 Sleep 상태라면 Runnable 상태로 바꿔준다.  
    - 각 LWP들은 자신의 차례가 오면 exit을 실행하므로써 종료하게된다.  

6. Exit
    - Exit을 실행하는 주체는 두 가지로 나뉜다. (Process, Thread)  
    - Process의 경우, 자신이 먼저 종료된다면 고아가된 스레드를 처리하기가 매우 까다로워진다. 그러므로 Sleep과 Wakeup을 통해 스레드를 모두 회수 할 때 까지 프로세스는 종료되지 않고 남아있게된다.  
    - Thread의 경우, 일반적인 exit과 마찬가지로 작동하며 자신을 호출한 프로세스를 Wakeup 시키고 Zombie 상태로 진입한다.  

```c
//Process sleep until all threads do exit
for(p = potable.proc; p < &ptable.proc[NPROC]; p++){
    if(curproc->pid == p->pid && p->tid != 0){
        if(p->state == ZOMBIE)
            thread_clean(p)     // 스레드 자원회수
    }else{
        thread_count++;
        p->killed = 1;
        if(p->state == SLEEPING)
            p->state = RUNNABLE;
    }
}
...
if(curproc->tid > 0)
    if(curproc->caller->killed != 0)
        curproc->caller->kiled = 1;        // Thread also changes process's killed variable if that is 0
```

7. Exec
     - Exec을 실행하게 될 경우 결과적으론 새로운 프로세스가 나타나야하며 다른 모든 LWP는 종료되어야만 한다.
     - 새로운 프로세스는 이전 프로세스와 Pid가 같으므로 Exit과 Exec을 동시에 하게 된다면 혼선이 일어난다.
     - 따라서 다른 모든 LWP의 killed를 1로 바꾸고 스케줄링이 일어나지 않도록 Sleep 상태로 전환한다.
     - 만약 Exec을 실행한 주체가 스레드라면 프로세스를 스레드로, 스레드를 프로세스로 바꿈으로써 Old Process를 스레드로 인식하게 만든다.
     - 그리고 Exec이 완료되면 Sleep 상태의 스레드를 자원 회수가 일어나기 전인 Zombie 상태로 바꿔줌으로써 새로운 프로세스가 종료될 때 자연스럽게 자원 회수가 일어 날 수 있도록 구현하였다.  

**Interaction with scheduler** 
1. Default Stride 
[기존의 Stride List]
![스크린샷_2019-06-02_오후_11.41.07](/uploads/652414f3cf3209c35279396b7d64a8aa/스크린샷_2019-06-02_오후_11.41.07.png)  
     - Default Stride는 모든 프로세스가 한번씩 동작해야 공통된 Default Stride pass가 증가한다.
     - 그러나 프로세스와 스레드가 Time slice를 공유해야하므로 기존의 switch 체크 방식에서 변화를 주었다.
     - 기본적으로 모든 스레드와 프로세스가 Stride List에 들어가지만, 한 LWP가 선택 될 경우 그 LWP와 Pid가 동일한 LWP의 swtich를 올려준다.(프로세스 간의 RR 보장)
     - 또한 선택된 LWP를 리스트의 가장 뒤로 보냄으로써 한 LWP 그룹 내에서 RR을 보장한다. ( Search는 리스트의 앞에서부터 일어나므로 같은 LWP 그룹내에서 RR을 보장할 수 있다.)

2. Share Stride
     - Default Stride와 달리 Share는 자신만의 Pass를 가진다.
     - Default Stride 와 공통적으로 Time slice를 스레드와 공유해야하므로 프로세스와 스레드 사이에서 Round Robin 을 적용하여 구현하였다.  
     - exec count를 체크하므로써 Default Stride의 switch와 비슷한 방식으로 작동한다.  

```c
           for(p = ptable.proc; p < &ptable.proc[NPROC]; p++){
                if(p->state == RUNNABLE && p->sched_state == SHARE && p->pid == temp->pid && p->data.share.exec_count != -1){
                    if(temp->data.share.exec_count == -1)
                        temp = p;
                    else if(p->data.share.exec_count < temp->data.share.exec_count)
                        temp = p;
                }
            }
            if(temp->data.share.exec_count == -1)
                for(p = ptable.proc; p < &ptable.proc[NPROC]; p++)
                    if(p->state == RUNNABLE && p->sched_state == SHARE &&p->pid == temp->pid)
                        p->data.share.exec_count = 0;
```

3. MFLQ
     - MLFQ는 스레드와 프로세스가 동등한 관계로 작동하므로 MLFQ 기존 알고리즘의 변화는 없다.

**Other Corner Case**  
1. 스레드가 스레드를 호출
     - 기존 작동 방식과 동일하게 작동해야하며, 자식스레드 회수를 하지않고 부모스레드가 종료될 경우 initproc을 부모로 갖게 구현하였다. (zombie가 출력)  

2. 스레드의 스레드가 메모리 영역 할당
     - 자식 스레드가 또 다시 스레드를 호출하거나 Sbrk를 호출 할 경우 메모리에 변화가 생긴다.
     - 만약 마스터 스레드(부모스레드)의 사이즈를 갖고 오게 될 경우 부모스레드의 마스터스레드(프로세스)의 사이즈와 달라 메모리 중복이 일어날 수 있다.
     - 따라서 프로세스 단위로 Pointing을 구현함으로써 언제든 최신 사이즈를 불러 올 수 있게 구현하였다. (caller 변수)