# CashTrack-Expense Tracker

A CLI based expense tracker built in C where user can add and manage their expense.

## **1. Project Goal :**

    *Digital tool for managing expenses

    *Help achieve financial goals

    *Eliminate manual log records

    *All with a better user experience

## **2. Problem**

People often lose track of day-to-day expenses because maintaing paper record is not convient

## **3. Target User**

While this project addresses general users, it would be useful to students or people who need to keep track of all their expense

## **4. Features:**

**1. Features in MVP**
    1. Menu-driven program allowing user to select:
        * Add a record
        * View all records
        * Edit an existing record
        * Search expense
        * Exit

    2. Adding a record follows a process of **answering few questions**:
        * How much?
        * To whom?
        * When?
        * Payment method
        * Additional notes about this expense

    3. Each record is identified with an **unique ID** (EXP01)

    4. **Confirmation** based saving of the expense record

    5. Storing records in binary file for **Data persistence** and **Fast access**

    6. Supports editing the fields after saving the record in case of wrong entry

    7. ASCII color code based error message and success message for better identification.

    2. Future enhancements
        1. Data export for further analysis

        2. Monthly Reports

        3. Password protection

## 5. **Functional Requirements**

* Allow User to add an expense
* Assign unique ID
* Save the record before returning to main menu
* Persistent data
* Search an expense with unique ID
* Display all records
* Differentiate normal prompts with error and sucess message using ASCII color codes

## **6. Non-Functional Requirements**

* Easy to use
* Simple menu
* Fast response
* Valid inputs

## **7. Data Design**

1. Unique ID - unique identification of records
2. Expense amount - store the amount paid
3. Merchant - field for storing to whom the payment made
4. Payment method - stores how the payment is made 
5. meta data (date, time) - stores date and time of the payment made
6. Description about the expense - Store the purpose of payment

## 8. **User Flow**

1. Main menu
    Select an option out of 5 options listed
2. Choose an option
    |__ 1. Add new record : 
            Fill prompted fields and allow user to confirm the entry before saving
    |__ 2. View all records :
            Display all the records saved
    |__ 3. Edit an existing record
            If user has entered a field wrongly and realizes later, this option allows them correct it based on a sub menu which lists all the fields and once edited user will be prompted again to confirm the record before saving
    |__ 4. Search 
            search a particular expense with it's unique ID
3. Return to menu 
    User is directed to main menu again once the operation(step 2) finishes

4. Exit
    Program terminates upon user selecting the last option "exit" in main menu

## 9. **Future Improvements**

1. Develop a web appliaction to provide modern easy interface

2. Statistics on expense categories

## 10. **Assumptions**

1. Single user

2. Internet not required

3. Data stored locally

4. User knows to work with command line