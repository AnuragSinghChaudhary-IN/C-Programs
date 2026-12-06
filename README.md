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
