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

Screenshots will be added in the `screenshots` folder.

Planned screenshots:

1. Git server running on Ubuntu
2. UFW firewall rules
3. git-shell configured for Git user
4. SSH access test
5. cgit web interface
6. Git clone test from client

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
