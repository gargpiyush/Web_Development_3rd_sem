# WelcomeApp - Node.js File CRUD Server

A simple Node.js HTTP server that performs basic file operations (Create, Read, Update/Append, and Delete) inside a local `files` directory using Node's built-in `http`, `fs`, and `path` modules.

## Features

- **Read** file content (`GET /read`)
- **Write** a new file (`POST /write`)
- **Append** content to an existing file (`PUT /append`)
- **Delete** a file (`DELETE /delete`)

## Prerequisites

- [Node.js](https://nodejs.org/) installed on your system

## Setup & Installation

1. Clone the repository:
   ```bash
   git clone [https://github.com/YOUR-USERNAME/YOUR-REPO-NAME.git](https://github.com/YOUR-USERNAME/YOUR-REPO-NAME.git)
   cd YOUR-REPO-NAME