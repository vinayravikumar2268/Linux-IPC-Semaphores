# Linux-IPC-Semaphores
Ex05-Linux IPC-Semaphores

# AIM:
To Write a C program that implements a producer-consumer system with two processes using Semaphores.

# DESIGN STEPS:

### Step 1:

Navigate to any Linux environment installed on the system or installed inside a virtual environment like virtual box/vmware or online linux JSLinux (https://bellard.org/jslinux/vm.html?url=alpine-x86.cfg&mem=192) or docker.

### Step 2:

Write the C Program using Linux Process API - Sempahores

### Step 3:

Execute the C Program for the desired output. 

# PROGRAM:

## Write a C program that implements a producer-consumer system with two processes using Semaphores.
SENDER:

#include <stdio.h>
#include <sys/ipc.h>
#include <sys/msg.h>
#include <string.h>

struct message {
    long type;
    char text[100];
};

int main()
{
    key_t key = ftok("msgfile", 65);
    int msgid = msgget(key, 0666 | IPC_CREAT);

    struct message msg;

    msg.type = 1;

    printf("Enter a message: ");
    fgets(msg.text, sizeof(msg.text), stdin);

    msgsnd(msgid, &msg, sizeof(msg.text), 0);

    printf("Message sent successfully!\n");

    return 0;
}
RECEIVER:
#include <stdio.h>
#include <sys/ipc.h>
#include <sys/msg.h>

struct message {
    long type;
    char text[100];
};

int main()
{
    key_t key = ftok("msgfile", 65);
    int msgid = msgget(key, 0666 | IPC_CREAT);

    struct message msg;

    msgrcv(msgid, &msg, sizeof(msg.text), 1, 0);

    printf("Received message: %s\n", msg.text);

    msgctl(msgid, IPC_RMID, NULL);

    return 0;
}




## OUTPUT
<img width="1569" height="1002" alt="image" src="https://github.com/user-attachments/assets/d399995d-29a1-4ab2-842b-1ba279134eb1" />






# RESULT:
The program is executed successfully.
