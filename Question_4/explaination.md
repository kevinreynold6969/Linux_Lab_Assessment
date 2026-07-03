# Command Explanations - Question 4

- `echo "Linux I/O Test" > log.txt`: I created a test file named `log.txt` to use in the I/O investigation.
- `lsof log.txt`: I checked whether `log.txt` was open by any running process.
- `lsof | head`: I listed the first 10 open file records from the system to observe active processes and their file descriptors.
- `ulimit -a`: I displayed the shell resource limits, including the number of open files, max user processes, and other key constraints.
- `echo "Hello World" > output.txt`: I redirected standard output into `output.txt` to verify file creation through stdout redirection.
- `cat output.txt`: I read the file back to confirm the content was written successfully.
- `ls nonexistentfile 2> error.txt`: I redirected the error output from a failing file listing into `error.txt`.
- `cat error.txt`: I confirmed the captured error message was `ls: cannot access 'nonexistentfile': No such file or directory`.
- `ls log.txt nonexistentfile > combined.txt 2>&1`: I combined stdout and stderr into `combined.txt` to show how both streams can be merged into one file.
- `cat combined.txt`: I verified that the combined output file captured the error from the failed `ls` command.
