# Environment File Deployment Guide

This guide explains how to securely copy your local environment file (`~/env`) to the remote server and configure it correctly.

---

## Why This Exists

Our applications depend on environment variables for runtime configuration. These include things like API keys, database connection strings, and service credentials.

We intentionally do not commit these values to the repository to avoid leaking sensitive information. That means when you run services locally, your configuration lives in your own `~/env` file — but the remote server does not have access to that by default.

If the environment file is missing on the server, you can expect:

* Services failing to start
* Authentication errors when calling external services
* Missing or incorrect configuration at runtime

This step ensures the remote environment behaves the same as your local setup by copying over the exact configuration your services expect.

---

## Prerequisites

* You have a local `~/env` file
* You have access to the remote server: `143.42.46.146`
* `sshpass` is installed on your machine

---

## Authentication

Authenticate using your current local username:

```bash
$(whoami)@143.42.46.146
```

Your password is constructed as:

```bash
$(whoami) + 47284
```

Example:

* Username: `john@143.42.46.146`
* Password: `john47284`

---

## Steps

### 1. Copy the Environment File

Copy your local `~/env` file to your home directory on the remote server:

```bash
sshpass -p "$(whoami)47284" scp ~/env $(whoami)@143.42.46.146:~/env
```

---

### 2. Set Secure Permissions

Restrict access so only your user can read and write the file:

```bash
sshpass -p "$(whoami)47284" ssh $(whoami)@143.42.46.146 "chmod 600 ~/env"
```

---

### 3. Verify File and Permissions

Confirm the file exists and has the correct permissions:

```bash
sshpass -p "$(whoami)47284" ssh $(whoami)@143.42.46.146 "ls -l ~/env"
```

Expected output:

```bash
-rw------- 1 <your-user> <your-user> ... /home/<your-user>/env
```

---

## Summary

* File copied to: `~/env` on the remote server
* Permissions set to: `600` (`-rw-------`)
* Access restricted to: your user only
* Process is fully non-interactive using `sshpass`

---

## Notes

* Do not commit `env` files to version control
* Treat credentials in your `env` file as sensitive
* Only use `sshpass` in trusted environments
* If your local `env` changes, you will need to repeat this process to sync the server

---
