# Command Explanations - Question 5

- `cd ~/Linux_Lab/Question5`: I navigated to the Question 5 workspace to run the storage investigation commands from the correct project directory.
- `lsblk`: I listed the block devices attached to the system, showing the available disks and their sizes.
- `df -h`: I checked mounted file systems with human-readable sizes, showing used and available capacity for each mount point.
- `df -i`: I checked inode usage for mounted file systems to verify inode availability and ensure the system is not inode-constrained.
- `mount | head -20`: I viewed the first 20 mounted file systems and their mount options to confirm the root file system type and key mount settings.
- `vi Storage_Assessment_Report.txt`: I opened the report file to record the storage analysis findings and then saved the document upon completion.
