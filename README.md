#include <iostream>
#include <fstream>
using namespace std;

class BankAccount
{
private:
    int accNo;
    char name[50];
    float balance;

public:
    void createAccount()
    {
        cout << "Enter Account Number: ";
        cin >> accNo;

        cout << "Enter Name: ";
        cin >> name;

        cout << "Enter Initial Balance: ";
        cin >> balance;
    }

    void showAccount()
    {
        cout << "\nAccount Number : " << accNo;
        cout << "\nName           : " << name;
        cout << "\nBalance        : " << balance << endl;
    }

    void deposit()
    {
        float amt;
        cout << "Enter Amount to Deposit: ";
        cin >> amt;

        balance += amt;
        cout << "Amount Deposited Successfully!\n";
    }

    void withdraw()
    {
        float amt;
        cout << "Enter Amount to Withdraw: ";
        cin >> amt;

        if (amt > balance)
        {
            cout << "Insufficient Balance!\n";
        }
        else
        {
            balance -= amt;
            cout << "Amount Withdrawn Successfully!\n";
        }
    }

    int getAccNo()
    {
        return accNo;
    }
};

int main()
{
    BankAccount b;
    int choice;

    do
    {
        cout << "\n===== BANK MANAGEMENT SYSTEM =====\n";
        cout << "1. Create Account\n";
        cout << "2. Display Account\n";
        cout << "3. Deposit Amount\n";
        cout << "4. Withdraw Amount\n";
        cout << "5. Exit\n";
        cout << "Enter Your Choice: ";
        cin >> choice;

        switch (choice)
        {
        case 1:
        {
            b.createAccount();

            ofstream file("bank.txt");
            file << "Account Created";
            file.close();

            cout << "Account Created Successfully!\n";
            break;
        }

        case 2:
            b.showAccount();
            break;

        case 3:
            b.deposit();
            break;

        case 4:
            b.withdraw();
            break;

        case 5:
            cout << "Thank You!\n";
            break;

        default:
            cout << "Invalid Choice!\n";
        }

    } while (choice != 5);

    return 0;
}
