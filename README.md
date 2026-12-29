# Project 8: Contact Book (Phone Book) 📞

A clean, practical **Python Contact Book (Phone Book)** project built as part of my hands-on coding practice. It lets you add, view, search, update, and delete contacts easily while demonstrating core Python logic and structure.

---

## ✨ Key Features
* Add a new contact (name, phone number, and details)
* View all saved contacts
* Search for a contact by name or phone number
* Update or delete existing contacts

---

## 📸 Screenshots & Notes
> **Note:** Replace the placeholder names below with your actual image file names (for example: `screenshot1.png` or `notes.jpg`).

![Project Notes 1](ttps://github.com/rohitkumar6202309632-design/Project-8-Contact-Book-Phone-book-/blob/main/IMG_20261229_110510.jpg)

![Project Notes 2](https://github.com/rohitkumar6202309632-design/Project-8-Contact-Book-Phone-book-/blob/main/IMG_20261229_110525.jpg)

![Project Notes 3] (https://github.com/rohitkumar6202309632-design/Project-8-Contact-Book-Phone-book-/blob/main/IMG_20261229_110541.jpg)

![Project Notes 4] (https://github.com/rohitkumar6202309632-design/Project-8-Contact-Book-Phone-book-/blob/main/IMG_20261229_110601.jpg)

---

## 💻 Source Code (`main.py`)
# Contact Book (Phone Book)

contacts = {}

# Add Contact
def add_contact():
    name = input("Enter contact name: ").strip()
    phone = input("Enter phone number: ").strip()

    contacts[name] = phone

    print("Contact added successfully!")


# View Contacts
def view_contacts():
    if not contacts:
        print("No contacts found!")

    else:
        print("\n------ Contact List ------")

        for name, phone in contacts.items():
            print(f"{name} : {phone}")


# Search Contact
def search_contact():
    name = input("Enter name to search: ").strip()

    if name in contacts:
        print(f"{name} : {contacts[name]}")

    else:
        print("Contact not found!")


# Delete Contact
def delete_contact():
    name = input("Enter name to delete: ").strip()

    if name in contacts:
        del contacts[name]

        print("Contact deleted successfully!")

    else:
        print("Contact not found!")


# Main Program
while True:

    print("\n------ Contact Book Menu ------")

    print("1. Add Contact")
    print("2. View Contacts")
    print("3. Search Contact")
    print("4. Delete Contact")
    print("5. Exit")

    choice = input("Enter your choice (1-5): ")

    if choice == "1":
        add_contact()

    elif choice == "2":
        view_contacts()

    elif choice == "3":
        search_contact()

    elif choice == "4":
        delete_contact()

    elif choice == "5":
        print("Good Bye!")
        break

    else:
        print("Invalid choice! Please enter 1-5.")

*
