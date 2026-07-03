# Command Explanations - Question 2

- `umask`: I checked the current umask value to understand the default permissions assigned to newly created files and directories on the system.
- `mkdir project_workspace`: I created the main project directory.
- `mkdir docs src backups`: I created three subdirectories within the project workspace to organize different types of project content.
- `touch docs/project_plan.txt`: I created an empty text file named project_plan.txt to serve as a placeholder for testing file permissions.
- `touch src/main.c`: I created an empty C source file named main.c in the src directory.
- `ls -R`: I executed this to display the recursive directory structure of the project workspace.
- `ls -l`: I ran this to view the permissions and ownership details of the created directories and files.
- `chmod 700 docs`: I changed the permissions of the docs directory to 700 so that only the owner can read, write, and execute within it, restricting access from other users and groups.
