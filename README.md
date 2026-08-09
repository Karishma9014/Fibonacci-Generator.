# Fibonacci-Generator.
The Fibonacci Generator is a simple C program that generates the Fibonacci series up to a specified number of terms. In the Fibonacci sequence, each number is the sum of the previous two numbers, starting with 0 and 1.
#include <stdio.h>

int main() {
    int n, i;
    int first = 0, second = 1, next;

    printf("===== Fibonacci Generator =====\n");
    printf("Enter the number of terms: ");
    scanf("%d", &n);

    printf("Fibonacci Series:\n");

    for(i = 1; i <= n; i++) {
        printf("%d ", first);
        next = first + second;
        first = second;
        second = next;
    }

    return 0;
}
sample input and output:-Enter the number of terms: 10
                         ===== Fibonacci Generator =====
                          Enter the number of terms: 10
                          Fibonacci Series:
                          0 1 1 2 3 5 8 13 21 34
Advantages:-
Easy to understand
Fast execution
Beginner-friendly
Helps understand number sequences
