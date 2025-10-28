#include <stdio.h>
#include <stdlib.h>
#include <string.h>

struct Train {
    int train_no;
    char train_name[50];
    char source[30];
    char destination[30];
    int seats;
    float fare;
};

struct Passenger {
    char name[50];
    int age;
    int train_no;
    struct Passenger *next;
};

struct Train trains[3] = {
    {101, "Express A", "Hyderabad", "Chennai", 50, 550.0},
    {102, "Express B", "Delhi", "Mumbai", 60, 800.0},
    {103, "Express C", "Bangalore", "Kolkata", 40, 1200.0}
};

struct Passenger *head = NULL;

void displayTrains() {
    printf("\nAvailable Trains:\n");
    printf("Train No\tTrain Name\tSource\t\tDestination\tSeats\tFare\n");
    for (int i = 0; i < 3; i++) {
        printf("%d\t\t%s\t\t%s\t\t%s\t\t%d\t%.2f\n",
               trains[i].train_no, trains[i].train_name, trains[i].source,
               trains[i].destination, trains[i].seats, trains[i].fare);
    }
}

void bookTicket() {
    struct Passenger *newP = (struct Passenger *)malloc(sizeof(struct Passenger));
    if (newP == NULL) {
        printf("Memory allocation failed!\n");
        return;
    }

    int train_no;
    displayTrains();
    printf("\nEnter Train Number to Book: ");
    scanf("%d", &train_no);

    int found = 0;
    for (int i = 0; i < 3; i++) {
        if (trains[i].train_no == train_no && trains[i].seats > 0) {
            found = 1;
            printf("Enter Passenger Name: ");
            scanf("%s", newP->name);
            printf("Enter Age: ");
            scanf("%d", &newP->age);
            newP->train_no = train_no;
            newP->next = head;
            head = newP;
            trains[i].seats--;
            printf("\n✅ Ticket booked successfully for %s on %s.\n",
                   newP->name, trains[i].train_name);
            break;
        }
    }

    if (!found) {
        printf("❌ Train not found or seats are full.\n");
        free(newP); // Prevent memory leak
    }
}

void displayPassengers() {
    struct Passenger *temp = head;
    if (temp == NULL) {
        printf("\nNo passengers booked yet.\n");
        return;
    }
    printf("\nPassenger Details:\n");
    printf("Name\t\tAge\tTrain No\n");
    while (temp != NULL) {
        printf("%s\t\t%d\t%d\n", temp->name, temp->age, temp->train_no);
        temp = temp->next;
    }
}

int main() {
    int choice;
    while (1) {
        printf("\n--- Railway Ticket Booking System ---\n");
        printf("1. Display Trains\n");
        printf("2. Book Ticket\n");
        printf("3. Display Passengers\n");
        printf("4. Exit\n");
        printf("Enter your choice: ");
        if (scanf("%d", &choice) != 1) {
            printf("Invalid input! Exiting.\n");
            break;
        }

        switch (choice) {
            case 1:
                displayTrains();
                break;
            case 2:
                bookTicket();
                break;
            case 3:
                displayPassengers();
                break;
            case 4:
                printf("Exiting program. Thank you!\n");
                exit(0);
            default:
                printf("Invalid choice! Try again.\n");
        }
    }
    return 0;
}


