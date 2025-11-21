# C-program
#include <stdio.h>
#include <string.h>
#include <ctype.h>   // for toupper()

#define MAX_ATTEMPTS 8

void displayWord(char word[], char guessed[], int length) {
    for (int i = 0; i < length; i++) {
        if (guessed[i]) {
            printf("%c ", word[i]);
        } else {
            printf("_ ");
        }
    }
    printf("\n");
}

int isWordGuessed(char guessed[], int length) {
    for (int i = 0; i < length; i++) {
        if (!guessed[i]) {
            return 0; // Some letters still not guessed
        }
    }
    return 1; // Word fully guessed
}

int main() {
    char word[] = "GALAXY"; // Word to guess
    int length = strlen(word);

    char guessed[20];  // Safer size
    for (int i = 0; i < length; i++) {
        guessed[i] = 0;
    }

    int attempts_used = 0;
    char guess;

    printf("Welcome to Guess & stress!\n");
    printf("You have %d attempts to guess the word.\n\n", MAX_ATTEMPTS);

    while (attempts_used < MAX_ATTEMPTS) {
        printf("Word: ");
        displayWord(word, guessed, length);

        printf("\nGuess a letter: ");
        scanf(" %c", &guess);
        guess = toupper(guess);

        int found = 0;

        for (int i = 0; i < length; i++) {
            if (word[i] == guess) {
                guessed[i] = 1;
                found = 1;
            }
        }

        if (!found) {
            attempts_used++;
            printf("\nIncorrect! You have %d attempts left.\n",
                   MAX_ATTEMPTS - attempts_used);
        } else {
            printf("\nGood guess!\n");
        }

        if (isWordGuessed(guessed, length)) {
            printf("\nCongratulations! You guessed the word: %s\n", word);
            return 0;
        }
    }

    printf("\nYou've run out of attempts! The word was: %s\n", word);
    printf("Better luck next time!\n");

    return 0;
}

DESCRIPTION:-

This program is a simple word-guessing game called "Guess & Stress" written in C. The computer stores a hidden word (“GALAXY”), and the player must guess it one letter at a time. The player has a maximum of 8 attempts to discover all the letters.
The program displays the word as underscores (_) for unguessed letters and fills in the correct letters as the player makes successful guesses. Each guess is converted to uppercase to ensure consistency. If the guessed letter appears in the word, it is revealed; otherwise, the attempt count increases.
The game continues until either:


The player correctly guesses all letters in the word


The player runs out of attempts


At the end, the program either congratulates the player for guessing the word or reveals the correct answer if the attempts are exhausted.
