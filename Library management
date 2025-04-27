#include <iostream>
#include <string>
#include <vector>
#include <map>
#include <iomanip>
#include <ctime>
#include <sstream>
using namespace std;

// ===================== Entity Classes =====================
class Book {
public:
    int id;
    string title, author, genre;
    bool available;

    Book(int _id, string _title, string _author, string _genre)
        : id(_id), title(_title), author(_author), genre(_genre), available(true) {}

    void display() const {
        cout << "[" << id << "] " << title << " by " << author << " (" << genre << ") - ";
        cout << (available ? "Available" : "Not Available") << endl;
    }
};

class User {
public:
    int id;
    string name, email, password;

    User(int _id, string _name, string _email, string _password)
        : id(_id), name(_name), email(_email), password(_password) {}

    void display() const {
        cout << "[" << id << "] " << name << " - " << email << endl;
    }
};

class BorrowRecord {
public:
    int recordId, userId, bookId;
    string borrowDate, returnDate;
    bool returned;

    BorrowRecord(int _recordId, int _userId, int _bookId, const string& _borrowDate)
        : recordId(_recordId), userId(_userId), bookId(_bookId), borrowDate(_borrowDate), returnDate(""), returned(false) {}

    void display() const {
        cout << "Record ID: " << recordId << ", User ID: " << userId << ", Book ID: " << bookId
             << ", Borrowed: " << borrowDate << (returned ? ", Returned: " + returnDate : ", Not Returned") << endl;
    }
};

// ===================== Library Class =====================
class Library {
private:
    vector<Book> books;
    vector<User> users;
    vector<BorrowRecord> records;
    int nextBookId = 1, nextUserId = 1, nextRecordId = 1;

    const string adminEmail = "admin@library.com";
    const string adminPassword = "admin123";
    User* loggedInUser = nullptr;
    bool isAdmin = false;

public:
    Library() {
        // Add sample books
        books.emplace_back(nextBookId++, "Harry Potter", "J.K. Rowling", "Fantasy");
        books.emplace_back(nextBookId++, "The Great Gatsby", "F. Scott Fitzgerald", "Classic");
        books.emplace_back(nextBookId++, "1984", "George Orwell", "Dystopian");
        books.emplace_back(nextBookId++, "To Kill a Mockingbird", "Harper Lee", "Fiction");
    }

    void registerUser() {
        string name, email, password;
        cout << "Enter name: "; getline(cin, name);
        cout << "Enter email: "; getline(cin, email);
        cout << "Enter password: "; getline(cin, password);

        users.emplace_back(nextUserId++, name, email, password);
        cout << "User registered successfully!\n";
    }

    bool login() {
        string email, password;
        cout << "Enter email: "; getline(cin, email);
        cout << "Enter password: "; getline(cin, password);

        if (email == adminEmail && password == adminPassword) {
            isAdmin = true;
            cout << "Admin logged in successfully.\n";
            return true;
        }

        for (auto& user : users) {
            if (user.email == email && user.password == password) {
                loggedInUser = &user;
                isAdmin = false;
                cout << "User logged in: " << user.name << endl;
                return true;
            }
        }
        cout << "Invalid credentials.\n";
        return false;
    }

    void logout() {
        loggedInUser = nullptr;
        isAdmin = false;
        cout << "Logged out successfully.\n";
    }

    void addBook() {
        string title, author, genre;
        cout << "Enter book title: "; getline(cin, title);
        cout << "Enter book author: "; getline(cin, author);
        cout << "Enter book genre: "; getline(cin, genre);

        books.emplace_back(nextBookId++, title, author, genre);
        cout << "Book added successfully!\n";
    }

    void listBooks() {
        cout << "\nAll Books:\n";
        for (const auto& b : books) b.display();
    }

    void listUsers() {
        cout << "\nAll Users:\n";
        for (const auto& u : users) u.display();
    }

    void borrowBook() {
        int bid;
        listBooks();
        cout << "Enter book ID: "; cin >> bid; cin.ignore();

        for (auto& b : books) {
            if (b.id == bid && b.available) {
                string date = getCurrentDate();
                records.emplace_back(nextRecordId++, loggedInUser->id, bid, date);
                b.available = false;
                cout << "Book borrowed successfully on " << date << "\n";
                return;
            }
        }
        cout << "Book not available or ID invalid.\n";
    }

    void returnBook() {
        int rid;
        cout << "Enter record ID to return: "; cin >> rid; cin.ignore();

        for (auto& r : records) {
            if (r.recordId == rid && !r.returned && (!isAdmin && r.userId == loggedInUser->id || isAdmin)) {
                r.returned = true;
                r.returnDate = getCurrentDate();
                for (auto& b : books) {
                    if (b.id == r.bookId) {
                        b.available = true;
                        break;
                    }
                }
                cout << "Book returned on " << r.returnDate << "\n";
                return;
            }
        }
        cout << "Invalid record ID or already returned.\n";
    }

    void viewBorrowedBooks() {
        cout << "\nBorrowed Books:\n";
        for (const auto& r : records) {
            if (!r.returned && (isAdmin || r.userId == loggedInUser->id)) r.display();
        }
    }

    void viewAllRecords() {
        cout << "\nAll Borrow Records:\n";
        for (const auto& r : records) r.display();
    }

    void userBorrowHistory() {
        int uid = isAdmin ? 0 : loggedInUser->id;
        if (isAdmin) {
            cout << "Enter user ID: "; cin >> uid; cin.ignore();
        }
        cout << "\nBorrow History for User " << uid << ":\n";
        for (const auto& r : records) {
            if (r.userId == uid) r.display();
        }
    }

    string getCurrentDate() {
        time_t t = time(0);
        tm* now = localtime(&t);
        stringstream ss;
        ss << (now->tm_year + 1900) << '-' << setw(2) << setfill('0')
           << (now->tm_mon + 1) << '-' << setw(2) << setfill('0') << now->tm_mday;
        return ss.str();
    }

    void displayMenu() {
        if (isAdmin) {
            cout << "\n===== Admin Menu =====\n";
            cout << "1. Add Book\n2. List Books\n3. Register User\n4. List Users\n5. View Borrowed Books\n6. View All Records\n7. User Borrow History\n8. Logout\nChoose an option: ";
        } else {
            cout << "\n===== User Menu =====\n";
            cout << "1. List Books\n2. Borrow Book\n3. Return Book\n4. View Borrowed Books\n5. View Borrow History\n6. Logout\nChoose an option: ";
        }
    }

    void run() {
        while (true) {
            cout << "\n=== Welcome to the Library System ===\n";
            cout << "1. Login\n2. Register\n3. Exit\nChoose an option: ";
            int choice;
            cin >> choice; cin.ignore();

            switch (choice) {
                case 1:
                    if (login()) mainMenu();
                    break;
                case 2:
                    registerUser();
                    break;
                case 3:
                    cout << "Goodbye!\n";
                    return;
                default:
                    cout << "Invalid choice.\n";
            }
        }
    }

    void mainMenu() {
        while (true) {
            displayMenu();
            int option;
            cin >> option; cin.ignore();
            if (isAdmin) {
                switch (option) {
                    case 1: addBook(); break;
                    case 2: listBooks(); break;
                    case 3: registerUser(); break;
                    case 4: listUsers(); break;
                    case 5: viewBorrowedBooks(); break;
                    case 6: viewAllRecords(); break;
                    case 7: userBorrowHistory(); break;
                    case 8: logout(); return;
                    default: cout << "Invalid choice.\n";
                }
            } else {
                switch (option) {
                    case 1: listBooks(); break;
                    case 2: borrowBook(); break;
                    case 3: returnBook(); break;
                    case 4: viewBorrowedBooks(); break;
                    case 5: userBorrowHistory(); break;
                    case 6: logout(); return;
                    default: cout << "Invalid choice.\n";
                }
            }
            cout << "\nPress Enter to continue...";
            cin.get();
        }
    }
};

// ===================== Main =====================
int main() {
    Library lib;
    lib.run();
    return 0;
}
