Smart Task Manager

A console-based Java application in package com.First to manage tasks in memory using HashMap<Integer, Task> (no database).

What It Does

• Add tasks under Personal or Professional
• View Personal, Professional, or all tasks
• Update a task title by ID
• Delete a task by ID
• Search a task by ID
• Mark a task as completed

Project Files

• com/First/SmartExecution.java — menu loop, input handling, ID counter
• com/First/TaskOperations.java — task operations interface
• com/First/TaskService.java — HashMap<Integer, Task> implementation
• com/First/Task.java — task model and console output format
• com/First/Category.java — category wrapper

How to Run

bash
javac com/First/*.java
java com.First.SmartExecution
Use code with caution.

Limitations

• Data resets when the program exits (in-memory only).
• HashMap does not guarantee display order.
• Blank titles are not blocked.

Documentation

Full project notes are in docs/Smart_Task_Manager_Documentation.docx.