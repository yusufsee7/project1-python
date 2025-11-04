# project1-python

orders = []  # List to store user's orders


def show_menu():
    print("\n--- Welcome to Our Restaurant ---")
    print("1. Breakfast")
    print("2. Starters")
    print("3. Mains")
    print("4. Desserts")
    print("5. Beverages")
    print("6. Get the Bill and Exit")


def show_question():
    print("\n--- Would you like to order anything else? ---")
    print("1. Breakfast")
    print("2. Starters")
    print("3. Mains")
    print("4. Desserts")
    print("5. Beverages")
    print("6. Get the Bill and Exit")


def add_order(item):
    """Adds an item to the order list"""
    orders.append(item)
    print(f"✅ Order received: {item}")


def show_breakfast():
    print("\n--- 🍳 Breakfast Menu ---")
    breakfast = {
        "1": ("Omelette", 11),
        "2": ("Avocado Toast", 12),
        "3": ("Pancake", 9),
        "4": ("Croissant", 10)
    }
    for key, (name, price) in breakfast.items():
        print(f"{key}. {name} - {price} $")

    choice = input("\nEnter the item number to order (press Enter to go back): ")
    if choice in breakfast:
        item = f"{breakfast[choice][0]} - {breakfast[choice][1]} $"
        add_order(item)
    elif choice.strip() != "":
        print("❌ Invalid choice!")


def show_starters():
    print("\n--- 🧆 Starters ---")
    starters = {
        "1": ("Onion Rings", 7),
        "2": ("Buffalo Wings (6 pcs)", 10),
        "3": ("Mozzarella Sticks", 8),
        "4": ("Crispy Calamari", 9)
    }
    for key, (name, price) in starters.items():
        print(f"{key}. {name} - {price} $")

    choice = input("\nEnter the item number to order (press Enter to go back): ")
    if choice in starters:
        item = f"{starters[choice][0]} - {starters[choice][1]} $"
        add_order(item)
    elif choice.strip() != "":
        print("❌ Invalid choice!")


def show_mains():
    print("\n--- 🍗 Mains ---")
    mains = {
        "1": ("Classic Cheeseburger", 13),
        "2": ("Pizza", 15),
        "3": ("Fish & Chips", 15),
        "4": ("Spaghetti", 13),
        "5": ("Shrimp Tacos (3 pcs)", 12)
    }
    for key, (name, price) in mains.items():
        print(f"{key}. {name} - {price} $")

    choice = input("\nEnter the item number to order (press Enter to go back): ")
    if choice in mains:
        item = f"{mains[choice][0]} - {mains[choice][1]} $"
        add_order(item)
    elif choice.strip() != "":
        print("❌ Invalid choice!")


def show_desserts():
    print("\n--- 🍰 Desserts ---")
    desserts = {
        "1": ("Cheesecake", 6),
        "2": ("Chocolate Cake", 7),
        "3": ("Tiramisu", 8),
        "4": ("Ice Cream", 3)
    }
    for key, (name, price) in desserts.items():
        print(f"{key}. {name} - {price} $")

    choice = input("\nEnter the item number to order (press Enter to go back): ")
    if choice in desserts:
        item = f"{desserts[choice][0]} - {desserts[choice][1]} $"
        add_order(item)
    elif choice.strip() != "":
        print("❌ Invalid choice!")


def show_beverages():
    print("\n--- ☕ Beverages ---")
    beverages = {
        "1": ("Coffee / Tea", 2),
        "2": ("Milkshake", 5),
        "3": ("Iced Coffee", 3),
        "4": ("Sprite", 2),
        "5": ("Water", 2)
    }
    for key, (name, price) in beverages.items():
        print(f"{key}. {name} - {price} $")

    choice = input("\nEnter the item number to order (press Enter to go back): ")
    if choice in beverages:
        item = f"{beverages[choice][0]} - {beverages[choice][1]} $"
        add_order(item)
    elif choice.strip() != "":
        print("❌ Invalid choice!")


def save_orders_to_file():
    """Saves the orders to a text file"""
    with open("orders.txt", "w") as file:
        if not orders:
            file.write("No orders have been made.\n")
        else:
            file.write("--- Your Bill ---\n")
            total = 0
            for item in orders:
                file.write(f"- {item}\n")
                price = int(item.split("-")[-1].replace("$", "").strip())
                total += price
            file.write(f"\nTotal Amount: {total} $\n")
            file.write("Thank you for dining with us!\n")


def load_previous_orders():
    """Loads previous orders from the file, if it exists"""
    try:
        with open("orders.txt", "r") as file:
            print("\n📂 Previous Orders:\n")
            print(file.read())
    except FileNotFoundError:
        print("\nNo previous orders found.")


def show_bill():
    """Displays the list of orders and the total amount"""
    print("\n--- 🧾 Your Bill ---")
    if not orders:
        print("No orders have been made yet.")
    else:
        total = 0
        for item in orders:
            print(f"- {item}")
            price = int(item.split("-")[-1].replace("$", "").strip())
            total += price
        print(f"\n💰 Total Amount: {total} $")

    print("\n🍽️ Thank you for dining with us! See you again!")

    # 💾 Save orders to file when bill is shown
    save_orders_to_file()
    print("🗂️ Your order has been saved to 'orders.txt'.")


def main():
    load_previous_orders()  # Show previous orders if any
    first_selection_made = False
    while True:
        if not first_selection_made:
            show_menu()
        else:
            show_question()
            first_selection_made = True

        choice = input("\nEnter a Choice (1-6): ")

        if choice in ("1", "2", "3", "4", "5"):
            first_selection_made = True

        if choice == "1":
            show_breakfast()
        elif choice == "2":
            show_starters()
        elif choice == "3":
            show_mains()
        elif choice == "4":
            show_desserts()
        elif choice == "5":
            show_beverages()
        elif choice == "6":
            show_bill()
            break
        else:
            print("❌ Invalid selection! Please enter a number between 1 and 6.")


if __name__ == "__main__":
    main()