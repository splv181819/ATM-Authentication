import datetime

class ATM:
    def __init__(self):
        self.balance = 10000   # Initial Balance
        self.pin = "1234"      # Default PIN
        self.transactions = []

    # Authentication
    def authenticate(self):
        for _ in range(3):
            entered_pin = input("Enter your 4-digit PIN: ")
            if entered_pin == self.pin:
                print("✅ Authentication Successful\n")
                return True
            else:
                print("❌ Incorrect PIN")
        print("🚫 Too many incorrect attempts. Card blocked.")
        return False

    # Check Balance
    def check_balance(self):
        print(f"💰 Available Balance: ₹{self.balance}")
        self.transactions.append(
            f"{datetime.datetime.now()} - Balance Checked"
        )

    # Deposit
    def deposit(self):
        amount = float(input("Enter amount to deposit: ₹"))
        if amount > 0:
            self.balance += amount
            print("✅ Deposit Successful")
            print(f"💰 Updated Balance: ₹{self.balance}")
            self.transactions.append(
                f"{datetime.datetime.now()} - Deposited ₹{amount}"
            )
        else:
            print("❌ Invalid Amount")

    # Withdraw
    def withdraw(self):
        amount = float(input("Enter amount to withdraw: ₹"))
        if amount > self.balance:
            print("❌ Insufficient Balance")
        elif amount <= 0:
            print("❌ Invalid Amount")
        else:
            self.balance -= amount
            print("✅ Withdrawal Successful")
            print(f"💰 Remaining Balance: ₹{self.balance}")
            self.transactions.append(
                f"{datetime.datetime.now()} - Withdrew ₹{amount}"
            )

    # Transaction History
    def show_transactions(self):
        print("\n📜 Transaction History:")
        if not self.transactions:
            print("No transactions yet.")
        else:
            for t in self.transactions:
                print(t)

# Main Program
def main():
    atm = ATM()

    print("===== Welcome to Python ATM =====")

    if not atm.authenticate():
        return

    while True:
        print("\n===== ATM MENU =====")
        print("1. Check Balance")
        print("2. Deposit")
        print("3. Withdraw")
        print("4. Transaction History")
        print("5. Exit")

        choice = input("Enter your choice: ")

        if choice == "1":
            atm.check_balance()
        elif choice == "2":
            atm.deposit()
        elif choice == "3":
            atm.withdraw()
        elif choice == "4":
            atm.show_transactions()
        elif choice == "5":
            print("🙏 Thank you for using our ATM!")
            break
        else:
            print("❌ Invalid Choice. Try Again.")

if __name__ == "__main__":
    main()
