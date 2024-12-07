# Encapsulation
Encapsulation is the principle of bundling the data (attributes) and the methods (functions) that operate on the data into a single unit, typically a class. It restricts direct access to the internal state of an object and allows controlled access through public methods. This protects the integrity of the object's data and enforces abstraction.

```cpp
class BankAccount {
private:
    // Private attribute (data hiding)
    double balance;

public:
    // Constructor to initialize balance
    BankAccount(double initialBalance) {
        if (initialBalance >= 0)
            balance = initialBalance;
        else
            balance = 0;
    }

    // Public method to access the balance
    double getBalance() const {
        return balance;
    }

    // Public method to modify the balance (controlled access)
    void deposit(double amount) {
        if (amount > 0) {
            balance += amount;
            cout << "Deposited: " << amount << endl;
        }
    }

    void withdraw(double amount) {
        if (amount > 0 && amount <= balance) {
            balance -= amount;
            cout << "Withdrew: " << amount << endl;
        } else {
            cout << "Invalid withdrawal amount!" << endl;
        }
    }
};

int main() {
    BankAccount account(1000);  // Initialize with a balance of 1000
    account.deposit(500);
    account.withdraw(300);
    cout << "Current Balance: " << account.getBalance() << endl;  // Outputs: 1200
    return 0;
}
```

![image](https://github.com/user-attachments/assets/ac1db74c-af37-4007-8f51-1072a8a1f4ab)

