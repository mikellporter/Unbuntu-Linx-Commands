# Unbuntu-Linx-Commands


# 🐧 Ubuntu Linux Terminal Cheat Sheet

A quick reference for common Ubuntu/Linux terminal commands.

---

## 📁 File & Directory Navigation

```bash
pwd                        # Print working directory
ls                         # List files in current directory
ls -la                     # List all files with details (including hidden)
cd /path/to/folder         # Change directory
cd ..                      # Go up one directory
cd ~                       # Go to home directory
tree                       # Display directory tree (install with: sudo apt install tree)
```

---

## 📄 File Operations

```bash
touch filename.txt         # Create a new empty file
mkdir new_folder           # Create a new directory
mkdir -p a/b/c             # Create nested directories
cp file.txt /path/         # Copy a file
cp -r folder/ /path/       # Copy a folder recursively
mv file.txt /path/         # Move or rename a file
rm file.txt                # Delete a file
rm -rf folder/             # Delete a folder and its contents (use with caution!)
ln -s /path/file link      # Create a symbolic link
```

---

## 📖 Viewing & Editing Files

```bash
cat file.txt               # Print file contents to terminal
less file.txt              # View file with scrolling (q to quit)
head -n 20 file.txt        # Show first 20 lines
tail -n 20 file.txt        # Show last 20 lines
tail -f logfile.log        # Follow a log file in real time
nano file.txt              # Open file in nano editor
vim file.txt               # Open file in vim editor
gedit file.txt             # Open file in GUI text editor
```

---

## 🔍 Search & Find

```bash
find / -name "file.txt"          # Find a file by name
find . -type f -name "*.log"     # Find all .log files in current directory
grep "search_term" file.txt      # Search for text in a file
grep -r "term" /path/            # Search recursively in a directory
grep -i "term" file.txt          # Case-insensitive search
locate filename                  # Quickly locate a file (uses index)
which python3                    # Find the path of a command
```

---

## 🔐 Permissions & Ownership

```bash
chmod 755 file.sh          # Set file permissions (rwxr-xr-x)
chmod +x file.sh           # Make a file executable
chown user:group file.txt  # Change file owner and group
ls -l                      # View file permissions
sudo command               # Run command as superuser
su - username              # Switch to another user
```

---

## 📦 Package Management (APT)

```bash
sudo apt update                     # Update package list
sudo apt upgrade                    # Upgrade all installed packages
sudo apt install package_name       # Install a package
sudo apt remove package_name        # Remove a package
sudo apt purge package_name         # Remove package and config files
sudo apt autoremove                 # Remove unused dependencies
apt list --installed                # List all installed packages
apt search package_name             # Search for a package
```

---

## 🖥️ System Info & Monitoring

```bash
uname -a                   # Display system info
hostname                   # Show the computer's hostname
uptime                     # Show how long system has been running
top                        # Live process monitor (q to quit)
htop                       # Enhanced process monitor (install: sudo apt install htop)
df -h                      # Show disk usage (human-readable)
du -sh /path/              # Show size of a folder
free -h                    # Show memory usage
lscpu                      # Display CPU info
lsblk                      # List all block devices
cat /etc/os-release        # Show Ubuntu version info
```

---

## ⚙️ Process Management

```bash
ps aux                     # List all running processes
kill PID                   # Kill a process by its ID
kill -9 PID                # Force kill a process
pkill process_name         # Kill a process by name
jobs                       # List background jobs
bg                         # Resume a job in the background
fg                         # Bring a background job to the foreground
nohup command &            # Run command that persists after logout
```

---

## 🌐 Networking

```bash
ip a                             # Show IP addresses
ping google.com                  # Test network connectivity
curl https://example.com         # Fetch a URL
wget https://example.com/file    # Download a file
ssh user@host                    # Connect to remote server via SSH
scp file.txt user@host:/path/    # Secure copy file to remote server
netstat -tuln                    # Show listening ports
ss -tuln                         # Modern alternative to netstat
nmap -sV host                    # Scan a host for open ports (install: sudo apt install nmap)
```

---

## 🗜️ Compression & Archives

```bash
tar -czvf archive.tar.gz folder/        # Compress a folder into .tar.gz
tar -xzvf archive.tar.gz               # Extract a .tar.gz archive
tar -cjvf archive.tar.bz2 folder/      # Compress using bzip2
zip -r archive.zip folder/             # Create a .zip archive
unzip archive.zip                      # Extract a .zip archive
gzip file.txt                          # Compress a file with gzip
gunzip file.txt.gz                     # Decompress a .gz file
```

---

## 👤 User Management

```bash
whoami                             # Show current user
id                                 # Show user ID and group info
adduser username                   # Add a new user
passwd username                    # Change a user's password
usermod -aG groupname username     # Add user to a group
deluser username                   # Delete a user
groups username                    # Show groups a user belongs to
last                               # Show recent login history
```

---

## 🔧 Disk & Storage

```bash
fdisk -l                   # List disk partitions (run as sudo)
mount /dev/sdb1 /mnt/usb   # Mount a device
umount /mnt/usb            # Unmount a device
fsck /dev/sda1             # Check and repair a filesystem
dd if=/dev/sda of=backup.img   # Create a disk image backup
```

---

## 🕒 Scheduling Tasks (Cron)

```bash
crontab -e                 # Edit your cron jobs
crontab -l                 # List current cron jobs
crontab -r                 # Remove all cron jobs

# Cron syntax: minute hour day month weekday command
# Example — run script every day at 2am:
# 0 2 * * * /path/to/script.sh
```

---

## 📝 Useful Shortcuts & Tricks

```bash
!!                         # Repeat last command
!n                         # Repeat command number n from history
history                    # Show command history
Ctrl + C                   # Cancel current command
Ctrl + Z                   # Suspend current command
Ctrl + A                   # Jump to beginning of line
Ctrl + E                   # Jump to end of line
Ctrl + R                   # Search command history
clear                      # Clear the terminal
alias ll='ls -la'          # Create a command shortcut (alias)
echo $PATH                 # Print the PATH variable
export VAR=value           # Set an environment variable
command1 | command2        # Pipe output of one command into another
command > file.txt         # Redirect output to a file (overwrite)
command >> file.txt        # Redirect output to a file (append)
command 2>&1 | tee log.txt # Log output including errors
```

---

## 🧰 Helpful One-Liners

```bash
# Show the 10 largest files in current directory
du -ah . | sort -rh | head -10

# Find and delete all .log files older than 7 days
find /var/log -name "*.log" -mtime +7 -delete

# Count lines in a file
wc -l file.txt

# Show real-time network usage
watch -n 1 "ss -s"

# List all open ports and their associated processes
sudo ss -tulnp

# Check if a package is installed
dpkg -l | grep package_name
```

---

> 💡 **Tip:** Use `man command` to open the manual for any command. Example: `man ls`
> 
> 💡 **Tip:** Add `--help` to most commands for a quick usage guide. Example: `ls --help`
