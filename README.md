#include <iostream>
#include <stack>
#include <string>
using namespace std;

// Book structure
struct Book {
    int id;
    string title;
    string author;
};

// Function to display all books in 2D format
void displayBooks(Book* books, int size) {
    if (size == 0) {
        cout << "No books to display.\n";
        return;
    }

    cout << "\n---------------- Library Books ----------------\n";
    cout << "ID\tTitle\t\tAuthor\n";
    cout << "----------------------------------------------\n";
    for (int i = 0; i < size; i++) {
        cout << books[i].id << "\t" << books[i].title << "\t\t" << books[i].author << endl;
    }
    cout << "----------------------------------------------\n";
}

// Linear search for a book by ID
void searchBook(Book* books, int size, int searchId) {
    for (int i = 0; i < size; i++) {
        if (books[i].id == searchId) {
            cout << "\nBook Found:\n";
            cout << "ID: " << books[i].id << ", Title: " << books[i].title << ", Author: " << books[i].author << endl;
            return;
        }
    }
    cout << "Book with ID " << searchId << " not found.\n";
}

// Main program
int main() {
    Book* books = new Book[100]; // dynamic array of books
    int bookCount = 0;
    stack<Book> deletedBooks;   // stack for undo delete

    int choice;

    do {
        cout << "\n======= Mini Library Menu =======\n";
        cout << "1. Add Book\n";
        cout << "2. Delete Book\n";
        cout << "3. Undo Delete\n";
        cout << "4. Search Book\n";
        cout << "5. Display All Books\n";
        cout << "0. Exit\n";
        cout << "Enter your choice: ";
        cin >> choice;
        cin.ignore(); // to handle getline

        if (choice == 1) {
            Book newBook;
            cout << "Enter Book ID: ";
            cin >> newBook.id;
            cin.ignore();

            cout << "Enter Title: ";
            getline(cin, newBook.title);

            cout << "Enter Author: ";
            getline(cin, newBook.author);

            *(books + bookCount) = newBook; // using pointer
            bookCount++;
            cout << "Book added successfully.\n";
        }

        else if (choice == 2) {
            if (bookCount == 0) {
                cout << "No books to delete.\n";
                continue;
            }

            int delId;
            cout << "Enter Book ID to delete: ";
            cin >> delId;

            bool found = false;
            for (int i = 0; i < bookCount; i++) {
                if (books[i].id == delId) {
                    deletedBooks.push(books[i]); // save to stack
                    // shift remaining books
                    for (int j = i; j < bookCount - 1; j++) {
                        books[j] = books[j + 1];
                    }
                    bookCount--;
                    cout << "Book deleted and added to Undo Stack.\n";
                    found = true;
                    break;
                }
            }
            if (!found) {
                cout << "Book not found.\n";
            }
        }

        else if (choice == 3) {
            if (deletedBooks.empty()) {
                cout << "Nothing to undo.\n";
            } else {
                Book restoredBook = deletedBooks.top();
                deletedBooks.pop();
                books[bookCount] = restoredBook;
                bookCount++;
                cout << "Undo successful: Book restored.\n";
            }
        }

        else if (choice == 4) {
            int searchId;
            cout << "Enter Book ID to search: ";
            cin >> searchId;
            searchBook(books, bookCount, searchId);
        }

        else if (choice == 5) {
            displayBooks(books, bookCount);
        }

        else if (choice != 0) {
            cout << "Invalid choice. Try again.\n";
        }

    } while (choice != 0);

    delete[] books; // cleanup
    cout << "Program ended.\n";
    return 0;
}
