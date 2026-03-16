from personal_account import PersonalAccount


account = PersonalAccount(1001, "John Smith")

print(account)

print("\nDeposit 500")
account.deposit(500)

print("Withdraw 200")
account.withdraw(200)

print("\nCurrent Balance:")
print(account.get_balance())

print("\nTransaction History:")
account.print_transaction_history()

print("\nUsing operator + to deposit 100")
account + 100

print("Using operator - to withdraw 50")
account - 50

print("\nFinal Balance:")
print(account.get_balance())