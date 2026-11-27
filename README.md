
# 🎓 Student Record Management System

A **Student Record Management System** developed using **C Programming**. This console-based application allows administrators and students to manage student records, update personal information, and store data using text files.

---

## ✨ Features

### 👨‍💼 Admin Mode

- 🔐 Admin password authentication.
- ➕ Add new student records.
- 🗑️ Remove student records using Student ID.
- 🔍 View individual student records.
- ✏️ Edit student grades.
- 🔑 Change admin password.

### 👤 User Mode

- 🔍 View personal student records.
- 🔑 Update personal password.
- ✏️ Edit personal name.

---

## 📝 Student Information

Each student record contains:

| Field | Description |
|---|---|
| 🆔 ID | Student identifier |
| 🔐 Password | Student password |
| 👤 Full Name | First, Second, and Third Name |
| 🎂 Age | Student age |
| ⚧️ Gender | Student gender |
| 📊 Total Grade | Student total grade |

---

## 🛠️ Technologies & Concepts

- 💻 C Programming Language
- 🏗️ Structures (`struct`)
- ⚙️ Functions
- 🔗 Pointers
- 📂 File Handling
- 🔤 String Manipulation
- 🧩 Header Files

---

## 📁 Project Structure

```text
Student-record/
│
├── .vscode/
├── admin.c
├── admin.h
├── file.txt
├── main.c
├── main.exe
├── methods.c
├── methods.h
├── user.c
├── user.h
└── README.md
```

---

## 📁 File Handling

The project uses text files to store student information instead of a database.

- 📄 `file.txt`: Stores the admin password and student records.
- 📝 `temp.txt`: Used as a temporary file when updating or deleting records.

---

## 🚀 Getting Started

### Prerequisites

- GCC Compiler.
- Windows operating system.

### Installation

1. Clone the repository:

```bash
git clone https://github.com/nooody2005/My-Student-Record-System.git
```

2. Navigate to the project directory:

```bash
cd My-Student-Record-System
```

3. Compile the source files:

```bash
gcc main.c admin.c methods.c user.c -o main.exe
```

4. Run the application:

```bash
main.exe
```

> **Note:** Make sure `file.txt` exists in the application's working directory and contains the required initial admin password.

---

## 💡 What I Learned

- Applying fundamental C programming concepts.
- Organizing code into multiple files and functions.
- Working with structures to represent student data.
- Reading and writing data using text files.
- Searching, editing, and deleting records.
- Implementing basic admin and user access modes.

---

## 🔮 Future Improvements

- 🔒 Improve password security.
- ✅ Add better input validation and error handling.
- 📋 Implement a complete View All Students feature.
- 🗄️ Improve the data storage approach.

---

**📌 Project Type:** Console Application

**💻 Language:** C

**📂 Data Storage:** Text Files
