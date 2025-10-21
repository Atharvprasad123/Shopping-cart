# 🛒 Python Shopping List & Receipt Generator

A simple command-line script that allows a user to enter a list of food items and their prices, and then generates a basic receipt with the total cost.

---

## ✨ Features

-   **Dynamic Item Entry:** Uses a `while` loop to continuously ask for items until the user decides to quit.
-   **User-Controlled Exit:** The user can type 'q' (or 'Q') to stop adding items.
-   **Data Storage:** Uses two separate lists (`foods` and `prices`) to store the items and their corresponding costs.
-   **Total Calculation:** Iterates through the `prices` list to calculate the final total.
-   **Basic Receipt:** Prints a list of all items purchased, followed by the total price.

---

## 🛠️ Technologies Used

-   **Python 3.x**

---

## 💻 How to Run

1.  Save the code as a Python file (e.g., `shopping.py`).
2.  Run the file from your terminal:

    ```bash
    python shopping.py
    ```

---

## 🧩 Example Usage

```bash
Enter a food item to buy (q to quit): Apple
Enter the price of Apple: $1.50
Enter a food item to buy (q to quit): Bread
Enter the price of Bread: $3.25
Enter a food item to buy (q to quit): Milk
Enter the price of Milk: $4.99
Enter a food item to buy (q to quit): q
------- Receipt ------
Apple
Bread
Milk
Your total is:$9.74
