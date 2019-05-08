## 1. SHELL

### Design of Shell

    1. 기본적인 작동 방식

        (1) 명령어 한줄 입력 처리
             buf[] = "ls -al ; pwd ; cat file"

        (2) 세미콜론을 기준으로 한 명령어 단위 파싱
             command_line[0] = "ls -al"
             command_line[1] = "pwd"
             command_line[2] = "cat file"

        (3) 한 명령어를 가져와 공백을 기준으로 파싱
             command_list[0] = "ls"
             command_list[1] = "-al"

        (4) fork() 함수를 통해 부모, 자식 프로세스로 분할

        (5) 자식 프로세스에서 execvp() 함수를 통해 명령어 실행

        (6) 부모 프로세스는 자식 프로세스가 끝날때 까지 wait()
       
    2. Interactive Mode
        
        shell 프로그램 실행시 추가적인 파일 입력이 없으면 Interactive Mode로 간주

        명령어 한줄 입력 받은 후 바로 처리 -> (1) ~ (6) 처리과정 순서대로 진행

        다른 명령어 없이 quit만 입력해야 프로그램 종료
        
    3. Batch Mode

        shell 프로그램 실행시 추가적인 파일 입력이 있어야만 Batch Mode로 간주 (하나의 파일만 입력)

        파일에 있는 모든 명령어를 입력 받고 세미콜론 파싱을 거쳐 한 번에 실행 -> EOF가 될 때까지 (1), (2)번 과정을 수행 후 (3) ~ (6) 처리과정 수행
        
        명령어 실행시 입력받았던 명령어 한 줄을 출력 ex) ls -al ; pwd ; cat file
        그러나, 세미콜론 기준으로 파싱을 하고 명령어를 실행 할 시에 몇번째 명령어 까지가 한 묶음이었는지 알 수 없음
        따라서, 한묶음 단위로 시작 인덱스를 저장 후 반복문을 실행할 때 명령어 묶음의 시작 명령어 일 경우 출력하도록 구현

        모든 명령어를 처리 후 자동적으로 종료
 
### Function


 **int Parse_with_semi(char *buf, char * command_line[], int count);**

    세미콜론을 기준으로 파싱을 하기위해 사용
  
    buf                        fgets를 통해 입력받은 명령어 한줄
    command_line     명령어들을 세미콜론으로 파싱하여 저장
    count                    현재 명령어 개수를 입력받음
    return                   세미콜론으로 인해 나뉘어진 명령어 수를 리턴

 **int Parse_with_space(char *command_line, char * command_list[]);**

    공백을 기준으로 파싱을 하기위해 사용
  
    command_line            명령어 한줄 [ex) ls -al] 을 갖고 있는 스트링 배열
    command_list             명령어들을 공백으로 파싱하여 저장
    return                          공백으로 인해 나뉘어진 명령어 수를 리턴