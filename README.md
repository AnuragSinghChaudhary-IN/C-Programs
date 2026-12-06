# C-Programs
Exp 1 - Implementation of Linked List using array.


#include <stdio.h>

#define MAX 100

int data[MAX];
int next[MAX];
int head = -1;
int freeIndex = 0;

void insert(int value)
{
    if (freeIndex == MAX)
    {
        printf("List is full!\n");
        return;
    }

    data[freeIndex] = value;
    next[freeIndex] = -1;

    if (head == -1)
    {
        head = freeIndex;
    }
    else
    {
        int temp = head;

        while (next[temp] != -1)
        {
            temp = next[temp];
        }

        next[temp] = freeIndex;
    }

    freeIndex++;
}
void display()
{
    int temp = head;

    if (head == -1)
    {
        printf("List is empty!\n");
        return;
    }

    printf("Linked List: ");

    while (temp != -1)
    {
        printf("%d -> ", data[temp]);
        temp = next[temp];
    }

    printf("NULL\n");
}

int main()
{
    int n, value, i;

    printf("Enter number of nodes: ");
    scanf("%d", &n);

    for (i = 0; i < n; i++)
    {
        printf("Enter value: ");
        scanf("%d", &value);

        insert(value);
    }

    display();

    return 0;
}


Exp 2 - Implementation of Linked List using Pointers.


#include <stdio.h>
#include <stdlib.h>

struct Node
{
    int data;
    struct Node *next;
};

void insert(struct Node **head, int value)
{
    struct Node *newNode, *temp;

    newNode = (struct Node*)malloc(sizeof(struct Node));

    newNode->data = value;
    newNode->next = NULL;

    if (*head == NULL)
    {
        *head = newNode;
    }
    else
    {
        temp = *head;

        while (temp->next != NULL)
        {
            temp = temp->next;
        }

        temp->next = newNode;
    }
}

void display(struct Node *head)
{
    struct Node *temp = head;

    printf("Linked List: ");

    while (temp != NULL)
    {
        printf("%d -> ", temp->data);
        temp = temp->next;
    }

    printf("NULL\n");
}

int main()
{
    struct Node *head = NULL;
    int n, value, i;

    printf("Enter number of nodes: ");
    scanf("%d", &n);

    for (i = 0; i < n; i++)
    {
        printf("Enter value: ");
        scanf("%d", &value);

        insert(&head, value);
    }

    display(head);

    return 0;
}





