# project1-python

def show_menu():
    print("\n--- Study Planner ---")
    print("1. Add new plan")
    print("2. View all plans")
    print("3. Search for plans on a specific date")
    print("4. Delete a plan")
    print("5. Exit")

def add_plan():
    lesson= input("Course name: ")
    date = input("Date (ex: 2025-10-26): ")
    time = input("Working time (minute): ")
    
    with open("plans.txt", "a", encoding="utf-8") as f:
        f.write(f"{lesson} | {date} | {time} minuted\n")
    print(f"✅ '{lesson}' lesson added!")

def show_plans():
    print("\n--- Registered Plans ---")
    try:
        with open("plans.txt", "r", encoding="utf-8") as f:
            contents = f.readlines()
            if not contents:
                print("No plans added yet.")
            else:
                for line in contents:
                    print(line.strip())
    except FileNotFoundError:
        print("No plans added yet. The file will be created.")

def search_by_date():
    searched_date = input("Which date are you looking for? (ex: 2025-10-27): ")
    found = False

    try:
        with open("plans.txt", "r", encoding="utf-8") as f:
            for line in f:
                if searched_date in line:
                    print(line.strip())
                    found = True
        if not found:
            print("❌ No plans found for this date.")
    except FileNotFoundError:
        print("There is no plan file yet. Please add a plan first.")

def plan_delete():
    will_be_deleted = input("Silmek istediğiniz dersin adını yazın: ")
    found = False

    try:
        with open("plans.txt", "r", encoding="utf-8") as f:
            plans = f.readlines()

        new_plans = []
        for line in plans:
            if will_be_deleted.lower() not in line.lower():
                new_plans.append(line)
            else:
                found = True

        with open("plans.txt", "w", encoding="utf-8") as f:
            f.writelines(new_plans)

        if found:
            print(f"🗑️ '{will_be_deleted}' plan named was deleted.")
        else:
            print("❌ No such plan was found.")
    except FileNotFoundError:
        print("There is no plan file yet. Please add a plan first.")

def main():
    while True:
        show_menu()
        choice = input("Your choice (1-5): ")
        if choice == "1":
            add_plan()
        elif choice == "2":
            show_plans()
        elif choice == "3":
            search_by_date()
        elif choice == "4":
            plan_delete()
        elif choice == "5":
            print("📘 The program is closing...")
            break
        else:
            print("Invalid selection, please enter 1-5.")

if __name__ == "__main__":
    main()