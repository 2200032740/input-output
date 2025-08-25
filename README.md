# input-output
Complete the function printNumber which takes an integer input from the user and prints it on the screen.
#include<stdio.h>
void printNumber(int num){
     printf("%d\n",num);
}
int main(){
    int n;
    printf("enter the number");
    scanf("%d",&n);
    printNumber(n);
    return 0;

}
