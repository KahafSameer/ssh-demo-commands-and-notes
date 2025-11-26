# DevOps Practice Session: Ubuntu EC2 User Management and SSH Setup

This README documents a hands-on DevOps practice session focused on setting up and managing multiple users on an Ubuntu EC2 instance. The session covers user creation, SSH key configuration, login testing across different environments (WSL and Windows CMD), sudo access management, and secure file transfers.

## Prerequisites

- An AWS EC2 instance running Ubuntu (e.g., Ubuntu 20.04 or later)
- SSH client installed on your local machine (available by default on WSL and Windows 10+)
- Basic knowledge of Linux commands and AWS EC2

## 1. EC2 Setup

### Default `ubuntu` User

The default user on an Ubuntu EC2 instance is `ubuntu`, which has sudo privileges by default. This user is part of the `sudo` group and can execute administrative commands.

### Creating New Users

Create additional users (`user1`, `user2`, `user3`) on the EC2 instance. Log in as `ubuntu` first, then run:

```bash
sudo useradd -m -s /bin/bash user1
sudo useradd -m -s /bin/bash user2
sudo useradd -m -s /bin/bash user3
```

- `-m`: Creates a home directory for the user
- `-s /bin/bash`: Sets the default shell to Bash

Set passwords for the new users (optional, as we'll use SSH keys for authentication):

```bash
sudo passwd user1
sudo passwd user2
sudo passwd user3
```

## 2. SSH Key Management

### Generating Keys Locally

Generate SSH key pairs locally for each user. On your local machine (WSL or Windows CMD):

```bash
ssh-keygen -t rsa -b 2048 -f user1-key -N ""
ssh-keygen -t rsa -b 2048 -f user2-key -N ""
ssh-keygen -t rsa -b 2048 -f user3-key -N ""
```

- `-t rsa`: Specifies RSA key type
- `-b 2048`: Sets key size to 2048 bits
- `-f userX-key`: Specifies the filename
- `-N ""`: No passphrase for simplicity

This creates `user1-key` (private key) and `user1-key.pub` (public key) files.

### Copying Public Keys to EC2

Copy the public keys to the EC2 instance and set up `authorized_keys`. First, log in as `ubuntu` to the EC2 instance, then switch to each user and configure SSH:

For each user (replace `userX` with `user1`, `user2`, `user3`):

```bash
# Switch to the user
sudo su - userX

# Create .ssh directory if it doesn't exist
mkdir -p ~/.ssh

# Append the public key to authorized_keys
echo "paste_public_key_here" >> ~/.ssh/authorized_keys
```

Replace `"paste_public_key_here"` with the actual content of `userX-key.pub` from your local machine.

### Permissions

Set correct permissions on the SSH directory and files:

```bash
chmod 700 ~/.ssh
chmod 600 ~/.ssh/authorized_keys
chown userX:userX ~/.ssh
```

- `700`: Owner has read, write, execute; others have no permissions
- `600`: Owner has read and write; others have no permissions
- `chown`: Ensures the user owns the directory

## 3. Login Testing

Test SSH logins from both WSL and Windows CMD using the generated keys.

### WSL Ubuntu Login

From WSL terminal:

```bash
ssh -p 2222 -i ~/userX-key userX@<EC2-IP>
```

- `-p 2222`: Specifies the SSH port (default is 22, but often changed for security)
- `-i ~/userX-key`: Path to the private key file
- `userX@<EC2-IP>`: Username and EC2 instance IP address

### Windows CMD Login

From Windows Command Prompt:

```bash
ssh -p 2222 -i C:\Users\Kahaf\userX-key userX@<EC2-IP>
```

Note: Ensure the key file path uses Windows-style paths (e.g., `C:\Users\Kahaf\userX-key`).

## 4. Sudo Access

### Adding User to Sudo Group

Grant sudo privileges to a user (e.g., `user2`):

```bash
sudo usermod -aG sudo user2
```

- `-aG sudo`: Appends the user to the `sudo` group without removing from other groups

### Verifying Sudo Access

Check group membership:

```bash
groups user2
```

Expected output should include `sudo`.

Test sudo functionality:

```bash
sudo whoami
```

Should return `root` if sudo access is working.

### Editing Sudoers File

For more granular control, edit the sudoers file:

```bash
sudo visudo
```

Add a line like:

```
user2 ALL=(ALL) NOPASSWD: ALL
```

This allows `user2` to run all commands as any user without a password prompt. Use with caution.

## 5. File Transfer

### Local → EC2 using SCP

Transfer files from your local machine to the EC2 instance:

From WSL:

```bash
scp -P 2222 -i ~/userX-key /path/to/local/file userX@<EC2-IP>:/home/userX/
```

From Windows CMD:

```bash
scp -P 2222 -i C:\Users\Kahaf\userX-key C:\path\to\local\file userX@<EC2-IP>:/home/userX/
```

- `-P 2222`: Specifies the port
- `-i`: Path to the private key
- Source and destination paths

### Notes on Windows vs WSL Path Differences

- WSL uses Unix-style paths (e.g., `~/userX-key` or `/mnt/c/Users/Kahaf/userX-key`)
- Windows CMD uses Windows-style paths (e.g., `C:\Users\Kahaf\userX-key`)
- Ensure the key file is accessible from the respective environment

## 6. Troubleshooting Notes

### Permission Denied Errors

- **Cause**: Incorrect permissions on `~/.ssh` or `authorized_keys`
- **Solution**: Ensure `chmod 700 ~/.ssh` and `chmod 600 authorized_keys`

### Key Not Accessible Errors

- **Cause**: Wrong path to the private key file
- **Solution**: Double-check the path; use absolute paths if needed

### Difference Between `ubuntu` and Normal Users

- `ubuntu` has sudo access by default
- Normal users (`user1`, `user2`, `user3`) need explicit sudo privileges
- Always test sudo commands after granting access

## Tips & Gotchas

- **Wrong Port**: Ensure you're using the correct SSH port (e.g., 2222 instead of 22)
- **Wrong Path**: Verify key file paths; Windows paths differ from WSL
- **Missing Sudoers Entry**: If `visudo` edits are incorrect, it can lock out sudo access—always test carefully
- **Firewall Rules**: Ensure AWS Security Groups allow inbound SSH on the specified port
- **Key Passphrases**: If keys have passphrases, you'll be prompted during login
- **Multiple Keys**: If you have multiple keys, specify the correct one with `-i`
- **EC2 IP Changes**: Note that EC2 public IPs can change on restart unless using Elastic IP

This setup provides a solid foundation for managing users and secure access on EC2 instances. Practice these steps to build confidence in DevOps workflows.
