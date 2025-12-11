# Number-guessing
game of guessing no.
#include<stdio.h>
#include<stdlib.h>
#include<time.h>
int main(){
int randomnumber, userguess;
srand(time(0));
  randomnumber = rand() % 100 + 1;
 printf ("Number Guessing Game\n");
 printf("A number from 1 to 100 is selected ,Start guessing\n");
 while(1)
 {
    printf("Enter your guess: ");
    scanf("%d",&userguess);
    if(userguess > randomnumber)
    {
        printf("Too High , Guess again.\n\n");
    } 
    else if(userguess < randomnumber)
    {
        printf("Too low , Guess again.\n\n");
    }
    else
    {
        printf("\n Congrulation you guess correct.\n");
        break;
    }
 }
 return 0;
}

