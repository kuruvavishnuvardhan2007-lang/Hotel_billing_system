# Hotel_billing_system
Project Title
Restaurant Billing System in C
Objective
The primary objective of this project is to create a simple console-based restaurant billing system using the C programming language. The system allows a user (e.g., a cashier) to:

Take a customer's name.

Display a fixed menu with item prices.

Allow the user to select items and quantities repeatedly.

Calculate the subtotal (Total Amount) of the selected items.

Calculate the Goods and Services Tax (GST) at a fixed rate of 5% on the subtotal.

Calculate the final bill amount (Final Amount).

Display a summary of the bill on the console.

Save the detailed bill, including a list of items and the final summary, to a text file named after the customer (e.g., CustomerName.txt).
How to Compile and Run the Program
The program is written in standard C and can be compiled and run using a C compiler like GCC.

Save the Code: Save the provided C code in a file named restaurant_billing.c.

Compile: Open a terminal or command prompt and use the GCC compiler to compile the source( file.gcc restaurant_billing.c -o restaurant_billing)
Run: Execute the compiled program from the terminal. (./restaurant_billing)
(Note: On Windows, you might run it as restaurant_billing.exe)
![WhatsApp Image 2025-12-11 at 20 51 34_c21585fc](https://github.com/user-attachments/assets/83200a4a-1a92-4dd2-9b73-6b35565824b8)
![WhatsApp Image 2025-12-11 at 20 51 34_ba811390](https://github.com/user-attachments/assets/52e45ce5-d454-4647-90f9-aa927bbbb85e)
![WhatsApp Image 2025-12-11 at 20 51 35_307ae00a](https://github.com/user-attachments/assets/3404a5ba-4623-40c6-bb96-8b3c10149dbe)
Any Important Notes or Assumptions
Customer Name Input: The program only reads the first word of the customer name (due to scanf("%49s", customerName);). Spaces in the name will terminate the input.

Menu and Pricing: The menu items and their prices are fixed and hardcoded within the source file. Any change requires recompilation.

GST Rate: The GST is fixed at 5% (0.05) for all items.

Error Handling: Basic error handling is present for file opening failures and invalid menu choices. Invalid choices are skipped, and the user is prompted to continue ordering.

File Output: The program saves the bill detail and summary to a text file in the same directory as the executable, named after the customer.
