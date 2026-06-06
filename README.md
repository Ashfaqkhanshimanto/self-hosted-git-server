# Self-Hosted Git Server

## Overview

This project demonstrates a private self-hosted Git server for internal developers. The server allows Git repositories to be accessed through SSH and viewed through a web interface.

The goal was to simulate a company-style internal Git hosting solution with controlled SSH access and a simple web interface for browsing repositories.

## Project Goals

- Configure a Linux server for private Git hosting
- Create a restricted Git user
- Use git-shell for limited access
- Configure SSH access
- Configure UFW firewall rules
- Set up a web interface using cgit
- Test cloning repositories from a client machine

## Technologies Used

- Ubuntu Server
- Git
- SSH
- git-shell
- UFW Firewall
- cgit
- Apache / Web server
- VirtualBox

## Features Implemented

- Private Git repository hosting
- SSH-based Git access
- Restricted shell for Git user
- Firewall rules for access control
- Web interface for viewing repositories
- Repository cloning from client machine

## Screenshots

### 1. git-shell Configured for Git User

This screenshot shows that the `git` user is configured with `git-shell`, preventing normal interactive shell access while still allowing Git operations over SSH.

![git-shell Configured](screenshots/01-git-shell-configured.png)

### 2. Inside Network SSH Password Access

This screenshot shows SSH access from the inside client using password authentication. The connection reaches the `git-shell` restriction message, confirming that authentication works but shell access is restricted.

![Inside Network SSH Password Access](screenshots/02-inside-network-ssh-password-access.png)

### 3. Outside Network SSH Private Key Access

This screenshot shows SSH access from the outside client using private key authentication. This demonstrates controlled external access to the Git server.

![Outside Network SSH Private Key Access](screenshots/03-outside-network-ssh-private-key-access.png)

### 4. UFW Firewall Rules

This screenshot shows the UFW firewall rules configured on the Git server to control SSH and HTTP access from internal and external networks.

![UFW Firewall Rules](screenshots/04-ufw-firewall-rules.png)

### 5. cgit Web Interface

This screenshot shows the cgit web interface displaying the hosted Git repository through a browser.

![cgit Web Interface](screenshots/05-cgit-web-interface.png)

### 6. Git Clone Test

This screenshot shows a repository clone test from the inside client, confirming that Git over SSH is working correctly.

![Git Clone Test](screenshots/06-inside-client-git-clone-test.png)
## What I Learned

- How Git works on a server
- How SSH is used for Git access
- How to restrict user shell access
- How to configure firewall rules
- How to provide a web interface for repositories
- How to test Git access from a client machine

## Future Improvements

- Add HTTPS
- Add user management
- Add automated backups
- Add repository permission groups
