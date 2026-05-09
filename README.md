Bank Account Management System in C 

Description

This is a simple Bank Account Management System developed in C using file handling. The program stores account details in a binary file and allows users to add, update, delete, and export account records.

Features
Add new bank accounts
Update account balance
Delete existing accounts
Generate a text file of all accounts
Minimum balance warning if balance goes below 500
Uses binary file storage for permanent data saving
Technologies Used
C Programming
File Handling
Structures
File Used
bank.dat → Stores account records in binary format
accounts.txt → Stores exported account details in text format
Structure Used
struct data
{
    int number;
    char name[20];
    float balance;
};
Menu Options
1. Create text file
2. Update account
3. Add account
4. Delete account
5. Exit
How It Works
Add Account
Enter account number
Enter customer name and balance
Data is saved into bank.dat
Update Account
Search account using account number
Deposit or withdraw amount
Displays warning if balance becomes less than 500
Delete Account
Removes account information from file
Create Text File
Reads all account records
Creates accounts.txt with account details
Compilation
gcc bank.c -o bank
Run Program
./bank
Sample Output
1. Create text file
2. Update account
3. Add account
4. Delete account
5. Exit
Enter choice:
Author

Developed using C Programming and File Handling concepts.
