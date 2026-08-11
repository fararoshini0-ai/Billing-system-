# Billing-system-
Implemented a Python Billing System to calculate subtotal, tax, and total bill amount.
print("===== BILLING SYSTEM =====")

item_name = input("Enter item name: ")
quantity = int(input("Enter quantity: "))
price = float(input("Enter price per item: "))

subtotal = quantity * price
tax = subtotal * 0.05
total = subtotal + tax

print("\n===== BILL =====")
print("Item     :", item_name)
print("Quantity :", quantity)
print("Price    :", price)
print("Subtotal :", subtotal)
print("Tax (5%) :", tax)
print("Total    :", total)
print("========================")
