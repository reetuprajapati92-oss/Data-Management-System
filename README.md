data = []

def add_data():
    name = input("Enter Name: ")
    age = input("Enter Age: ")
    email = input("Enter Email: ")

    record = {
        "name": name,
        "age": age,
        "email": email
    }

    data.append(record)
    print("Data added successfully!")


def view_data():
    if not data:
        print("No data available.")
        return

    for i, record in enumerate(data, start=1):
        print("\nRecord", i)
        print("Name :", record["name"])
        print("Age  :", record["age"])
        print("Email:", record["email"])


def search_data():
    name = input("Enter name to search: ")

    for record in data:
        if record["name"].lower() == name.lower():
            print("\nData Found!")
            print("Name :", record["name"])
            print("Age  :", record["age"])
            print("Email:", record["email"])
            return

    print("Data not found.")


def update_data():
    name = input("Enter name to update: ")

    for record in data:
        if record["name"].lower() == name.lower():
            record["age"] = input("Enter new age: ")
            record["email"] = input("Enter new email: ")
            print("Data updated successfully!")
            return

    print("Data not found.")


def delete_data():
    name = input("Enter name to delete: ")

    for record in data:
        if record["name"].lower() == name.lower():
            data.remove(record)
            print("Data deleted successfully!")
            return

    print("Data not found.")


while True:
    print("\n===== DATA MANAGEMENT SYSTEM =====")
    print("1. Add Data")
    print("2. View Data")
    print("3. Search Data")
    print("4. Update Data")
    print("5. Delete Data")
    print("6. Exit")

    choice = input("Enter your choice: ")

    if choice == "1":
        add_data()
    elif choice == "2":
        view_data()
    elif choice == "3":
        search_data()
    elif choice == "4":
        update_data()
    elif choice == "5":
        delete_data()
    elif choice == "6":
        print("Thank you!")
        break
    else:
        print("Invalid choice!")
