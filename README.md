class Product:
    def __init__(self, product_id, name, quantity, min_stock=5):
        self.product_id = product_id
        self.name = name
        self.quantity = quantity
        self.min_stock = min_stock

    def add_stock(self, amount):
        self.quantity += amount

    def remove_stock(self, amount):
        if amount > self.quantity:
            return False
        self.quantity -= amount
        return True

    def is_critical(self):
        return self.quantity <= self.min_stock

    def __str__(self):
        status = " LOW STOCK!" if self.is_critical() else "OK"
        return f"ID: {self.product_id} | {self.name} | Stock: {self.quantity} | Status: {status}"


class Warehouse:
    def __init__(self):
        self.products = {}

    def add_product(self, product):
        self.products[product.product_id] = product

    def get_product(self, product_id):
        return self.products.get(product_id)

    def list_products(self):
        for product in self.products.values():
            print(product)

    def increase_stock(self, product_id, amount):
        product = self.get_product(product_id)
        if product:
            product.add_stock(amount)
            print("Stock updated.")
        else:
            print("Product not found.")

    def decrease_stock(self, product_id, amount):
        product = self.get_product(product_id)
        if product:
            if product.remove_stock(amount):
                print("Stock reduced.")
            else:
                print("Not enough stock!")
        else:
            print("Product not found.")




warehouse = Warehouse()

while True:
    print("\n--- Warehouse Management ---")
    print("1- Add Product")
    print("2- Increase Stock")
    print("3- Decrease Stock")
    print("4- List Products")
    print("5- Exit")

    choice = input("Select: ")

    if choice == "1":
        pid = input("Product ID: ")
        name = input("Product Name: ")
        qty = int(input("Quantity: "))
        warehouse.add_product(Product(pid, name, qty))
        print("Product added.")

    elif choice == "2":
        pid = input("Product ID: ")
        amount = int(input("Amount to add: "))
        warehouse.increase_stock(pid, amount)

    elif choice == "3":
        pid = input("Product ID: ")
        amount = int(input("Amount to remove: "))
        warehouse.decrease_stock(pid, amount)

    elif choice == "4":
        warehouse.list_products()

    elif choice == "5":
        print("Exiting...")
        break

    else:
        print("Invalid selection.")# stock-system
This project is a command-line warehouse management application written in Python, built using Object-Oriented Programming (OOP) concepts such as classes, encapsulation, and object interaction. It allows adding products, updating stock quantities, and tracking low-stock items.
