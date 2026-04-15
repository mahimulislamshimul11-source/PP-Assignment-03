#include <stdio.h>
#include <stdlib.h>
#include <string.h>

#define MAX_NAME 50
#define MAX_PLAYERS 100
#define FILE_NAME "matches.txt"

// --- DATA STRUCTURES ---

// Structure to store player statistics
typedef struct {
    char name[MAX_NAME];
    int wins;
    int losses;
} Player;

// --- FUNCTIONS ---

// Function to find a player index in the array by name
// Returns -1 if not found
int find_player(Player players[], int count, char name[]) {
    for (int i = 0; i < count; i++) {
        if (strcmp(players[i].name, name) == 0) {
            return i;
        }
    }
    return -1;
}

// Assignment 2: Writing Data to File
void record_match() {
    char winner[MAX_NAME], loser[MAX_NAME];
    int w_score, l_score;

    printf("\nEnter Result (WinnerName Score LoserName Score): ");
    if (scanf("%s %d %s %d", winner, &w_score, loser, &l_score) != 4) {
        printf("Invalid input format.\n");
        return;
    }

    FILE *file = fopen(FILE_NAME, "a");
    if (file == NULL) {
        printf("Error: Could not open file for writing!\n");
        return;
    }

    fprintf(file, "%s %d %s %d\n", winner, w_score, loser, l_score);
    fclose(file);
    printf("Match saved to %s\n", FILE_NAME);
}

// Assignment 2: Reading Data from File + Storing in Structures
void view_rankings() {
    FILE *file = fopen(FILE_NAME, "r");
    if (file == NULL) {
        printf("\nNo history found. Record a match first!\n");
        return;
    }

    Player players[MAX_PLAYERS];
    int playerCount = 0;

    char w_name[MAX_NAME], l_name[MAX_NAME];
    int w_pts, l_pts;

    // Process the file and store data into the Player structure array
    while (fscanf(file, "%s %d %s %d", w_name, &w_pts, l_name, &l_pts) != EOF) {
        
        // Handle Winner
        int w_idx = find_player(players, playerCount, w_name);
        if (w_idx == -1) {
            strcpy(players[playerCount].name, w_name);
            players[playerCount].wins = 1;
            players[playerCount].losses = 0;
            playerCount++;
        } else {
            players[w_idx].wins++;
        }

        // Handle Loser
        int l_idx = find_player(players, playerCount, l_name);
        if (l_idx == -1) {
            strcpy(players[playerCount].name, l_name);
            players[playerCount].wins = 0;
            players[playerCount].losses = 1;
            playerCount++;
        } else {
            players[l_idx].losses++;
        }
    }
    fclose(file);

    // Simple Bubble Sort to rank by wins (Descending)
    for (int i = 0; i < playerCount - 1; i++) {
        for (int j = 0; j < playerCount - i - 1; j++) {
            if (players[j].wins < players[j+1].wins) {
                Player temp = players[j];
                players[j] = players[j+1];
                players[j+1] = temp;
            }
        }
    }

    // Display the structured data
    printf("\n--- TABLE TENNIS RANKINGS ---\n");
    printf("%-15s | %-5s | %-5s\n", "Player Name", "Wins", "Losses");
    printf("------------------------------------\n");
    for (int i = 0; i < playerCount; i++) {
        printf("%-15s | %-5d | %-5d\n", players[i].name, players[i].wins, players[i].losses);
    }
}

int main() {
    int choice;

    while (1) {
        printf("\n1. Record Match Result\n2. View Rankings & History\n3. Exit\nChoice: ");
        if (scanf("%d", &choice) != 1) break;

        switch (choice) {
            case 1: record_match(); break;
            case 2: view_rankings(); break;
            case 3: exit(0);
            default: printf("Invalid choice.\n");
        }
    }
    return 0;
}