Object-Oriented Programming assignemnt 1
Assignment Information
Assignment Title: Object-Oriented Programming Tutorials
Student Name: Azzam osman seed ahmed momen
Student ID: 202506010016
Course: software eng
Course Description
This course introduces the fundamental principles and practical application of object-oriented programming using the Java programming language. It develops problem-solving skills through the design and implementation of classes, objects, constructors, methods, inheritance, encapsulation, abstraction, collections, file handling, and graphical user interfaces.

The tutorials in this repository provide progressive hands-on practice, moving from basic Java syntax and repository management to the development of small, reusable, and interactive applications.

Repository Structure
.
├── tutorial_1/       # GitHub Codespaces setup and introductory Java programs
├── tutorial_2/       # Classes, objects, constructors, and methods
├── tutorial_3-4/     # Inheritance and method overriding
├── week_5/           # Encapsulation and student information management
├── week_6/           # Employee and lecturer inheritance hierarchy
├── week_7/           # Abstraction and smart home appliances
├── week_8-9/         # ArrayList collections and text-file handling
├── week_10/          # Java Swing programming quiz application
└── README.md         # Project documentation

Directory names may differ slightly depending on how the tutorials were created in the repository. The structure above represents the intended organization of the completed activities.

Tutorial Summary
Week 1 — Getting Started with GitHub Codespaces
The first tutorial introduced GitHub repository creation, GitHub Codespaces, basic Git commands, and Java project organization. The activities included creating the first tutorial directory and completing introductory programs such as HelloWorld.java and StudentGrade.java.

Week 2 — Java Programming Fundamentals
This tutorial focused on creating Java classes and using objects, constructors, attributes, and methods. A Student class was created to store student information and provide methods for displaying details and performing simple actions.

Weeks 3–4 — Inheritance and Polymorphism
The tutorials introduced an inheritance hierarchy based on a university scenario. A general Person class was extended by Student and Lecturer classes. Method overriding was used so that each type of person could introduce themselves in its own way. This demonstrated inheritance, specialization, and polymorphic behavior.

Week 5 — Encapsulation and Student Information
This tutorial applied encapsulation to a student information system. Student data such as the student ID, name, and CGPA was declared private and accessed through getters and setters. The activity demonstrated how access control protects object data and prevents direct, uncontrolled modification.

Week 6 — Employee and Lecturer Classes
The sixth tutorial extended the inheritance concept through an employee and lecturer model. Common employee information was placed in a parent class, while lecturer-specific information, such as the subject taught, was added to the child class. The activity also introduced additional employee data such as department information.

Week 7 — Abstraction with Smart Home Appliances
This tutorial explored abstraction through a smart home appliance management system. A common abstract appliance class defined shared behavior such as turning an appliance on or off and displaying its brand. Specific appliance classes could then implement their own operating behavior while using the same common interface.

Weeks 8–9 — Collections and File Handling
The tutorials introduced ArrayList for storing multiple tasks dynamically. Users could enter tasks, display them in a task list, save them to a text file, and load them again when the program was run. This connected collection handling with persistent file input and output.

Week 10 — Java Swing Quiz Application
The final tutorial combined object-oriented programming with a graphical user interface. A Java Swing quiz application presented questions and answer choices to the user. The application checked the selected answer and provided feedback, demonstrating event handling, GUI components, and the organization of application data using classes.

Technologies Used
Java
Java Swing for the graphical quiz interface
Object-oriented programming principles
Classes and objects
Constructors and methods
Encapsulation
Inheritance
Polymorphism
Abstraction
ArrayList for collection management
Java file I/O for reading and writing text files
Git and GitHub for version control
GitHub Codespaces for the development environment
How to Run the Projects
Prerequisites
Install the Java Development Kit (JDK).

Confirm that Java is available from the terminal:

java --version
javac --version

Clone the repository or open it in GitHub Codespaces.

Running a Tutorial
Change into the directory containing the tutorial you want to run. For a simple Java program:

cd tutorial_2
javac *.java
java Main

For tutorials with a specific entry-point class, compile the Java files and run the class containing the main method:

cd week_7
javac *.java
java Main

For the Week 8–9 task application, ensure that the program has permission to create or read task.txt in its working directory:

cd week_8-9
javac *.java
java Main

To launch the Week 10 Swing quiz:

cd week_10
javac *.java
java QuizBattleGUI

If a tutorial uses a different class name for its entry point, replace Main or QuizBattleGUI with the name of the class that contains public static void main(String[] args).

Reflection Summary
These tutorials provided a gradual introduction to designing and developing Java applications using object-oriented techniques. The early activities established the foundations of Java syntax, classes, objects, constructors, and methods. Later activities made the design more structured by applying encapsulation, inheritance, polymorphism, and abstraction to practical scenarios such as university personnel, student records, employees, and smart home appliances.

The collection and file-handling tutorials showed how a program can manage multiple values and preserve information after it closes. The final Swing quiz demonstrated how the same object-oriented concepts can be combined with event-driven programming to create an interactive application.

Overall, the tutorial series improved my ability to translate real-world requirements into classes and relationships, organize Java source files, reuse code through inheritance, protect data through encapsulation, and create programs that are both functional and easier to maintain. It also reinforced the importance of testing each component and using GitHub to manage programming work systematically.