# Java-file-I-O---Notes-app
"Java Notes App: A simple text-based notes manager that allows users to add, view, and manage notes. Notes are stored in a file, ensuring data persistence. Easy-to-use interface for seamless note-taking experience."
*How the Java Notes App Works:*

1. *User Menu*: The app displays a menu with options to add notes, view notes, or exit.
2. *Adding Notes*: When a user chooses to add a note, they enter their note, and it's saved to a file named "notes.txt".
3. *Viewing Notes*: When a user chooses to view notes, the app reads the "notes.txt" file and displays all saved notes.
4. *File Operations*: The app uses `FileWriter` to write notes to the file and `Scanner` to read notes from the file.

*Key Points:*

- Notes are stored in a file, allowing data to persist between sessions.
- The app handles errors, such as file not found or IO exceptions.
- The app provides a simple text-based interface for user interaction.

