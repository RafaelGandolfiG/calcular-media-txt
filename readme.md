# 🎓 Academic Grade Management System

A Python-based academic management system developed using **Object-Oriented Programming (OOP)**, text file persistence, and Pandas for data visualization.

The project provides a command-line interface (CLI) to manage students, classes, subjects, grades, and academic performance.

## 🚀 Features

### 👨‍🎓 Student Management
- Register students in different classes.
- Automatically assign student IDs.
- Remove students using their ID and name.
- View students and their academic information.

### 📚 Subject Management
- Enroll students in subjects.
- Associate each subject with a professor.
- Manage multiple subjects for each student.

### 📝 Grade Management
- Add and remove student grades.
- Store up to three grades per subject.
- Calculate individual subject averages.
- Calculate each student's overall average.
- Display grades and academic results using Pandas tables.

### 📊 Academic Performance
- Automatically classify students according to their averages.
- Generate class summaries.
- Calculate the overall average of each class.
- Display academic performance in organized tables.

**Academic classification:**

| Average | Status |
|---|---|
| 6.0 – 10.0 | Approved |
| 4.0 – 5.99 | Final Exam |
| Below 4.0 | Failed |

### 🔐 Authentication
- Create user accounts.
- Log in using an email and password.
- Validate login credentials stored in a text file.

### 💾 Data Persistence
- Save student information, subjects, and grades in `.txt` files.
- Automatically load previously saved academic data when the application starts.
- Preserve records between executions.

## 🛠️ Technologies

- **Python 3.10+** — Main programming language
- **Pandas** — Data manipulation and tabular visualization
- **Object-Oriented Programming** — Classes, objects, and methods
- **TXT Files** — Local data persistence
- **Git & GitHub** — Version control

## 📂 Project Structure

```text
calcular-media-txt/
│
├── app.py          # Main application entry point
├── aluno.py        # Student class
├── turma.py        # Class management and performance
├── materia.py      # Subject class
├── dados.py        # Predefined classes and subjects
├── funcoes.py      # System functions and menus
├── notas.txt       # Student and grade records
├── logins.txt      # Authentication records
├── .gitignore      # Git exclusion rules
└── README.md       # Project documentation
```

## ⚙️ Installation and Execution

**1. Clone the repository**

```bash
git clone https://github.com/RafaelGandolfiG/calcular-media-txt.git
```

**2. Navigate to the project directory**

```bash
cd calcular-media-txt
```

**3. Install the required dependency**

```bash
pip install pandas
```

**4. Run the application**

```bash
python app.py
```

## 🖥️ How to Use

When the application starts, users can log in or create an account.

```text
Welcome!

[1] Log in
[2] Create account
[0] Exit
```

After authentication, the main menu provides access to academic management features.

```text
[1] Add student
[2] Remove student
[3] Add grade
[4] Remove grade
[5] Enroll in subject
[6] Save data
[7] Class area
[8] Student area
[0] Exit
```

### Student Area

Users can access:

- Average grades by subject.
- Overall student average and academic status.
- Individual grades for a selected subject.

### Class Area

Users can view student lists, academic performance, and summaries of approved students, students requiring a final exam, and failed students.

## 📈 Example Output

Example of a student performance table:

| Class | ID | Student | Average | Status |
|---|---|---|---|---|
| 1CCPI | 1 | Rafael | 9.00 | Approved |
| 1CCPI | 2 | Carlos | 5.00 | Final Exam |
| 1CCPI | 3 | Guilherme | 3.00 | Failed |

Example of class averages:

| Class | Overall Average |
|---|---|
| 1CCPH | 7.50 |
| 1CCPI | 6.25 |
| 1CCPJ | 8.00 |

*The values above are illustrative.*

## 💾 Data Storage

Student records are saved in `notas.txt`, using semicolons (`;`) to separate fields.

Example:

```text
1CCPI;1;Rafael;Python;Russi;8.0;9.0;10.0
1CCPI;1;Rafael;Data Structures;Erick;7.0;8.0;9.0
```

Each record contains the class, student ID, student name, subject, professor, and grades.

The application loads these records when it starts, allowing previously saved information to be reused.

## 🧠 Concepts Applied

This project demonstrates practical knowledge of:

- Object-Oriented Programming (OOP)
- Python classes and methods
- Lists and dictionaries
- Loops and conditional statements
- File handling and persistence
- Exception handling
- Modular programming
- Data manipulation with Pandas

## 🔒 Security Notice

The current authentication system uses plain-text credentials for educational purposes.

It is not intended for production use. A production version should implement secure password hashing, input validation, and appropriate protection of user information.

## 🔮 Future Improvements

- Replace TXT persistence with an SQL database.
- Implement secure password hashing.
- Add automated tests.
- Improve input validation and error handling.
- Develop a graphical user interface.
- Export academic reports to CSV or PDF.

## 👨‍💻 Author

Developed by **Rafael Gandolfi**, Computer Science student at FIAP.

[GitHub Profile](https://github.com/RafaelGandolfiG)

## 📌 Repository

[Academic Grade Management System — GitHub](https://github.com/RafaelGandolfiG/calcular-media-txt)

---

*An educational project focused on applying Python programming concepts to academic data management.*