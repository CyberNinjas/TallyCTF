
# TallyCTF 🏁

> A lightweight Capture The Flag (CTF) scoreboard and event management platform built for security competitions and training environments.

---

## 📌 Overview

TallyCTF is a web-based platform designed to manage CTF events, track team scores in real time, and simplify event administration for organizers. It provides a simple setup process and a flexible structure for customization.

---

## 📚 Table of Contents

- [Installation](#installation)
- [Usage](#usage)
- [Development](#development)
- [Contributing](#contributing)
- [License](#license)

---

## ⚙️ Installation

### 1. Install Prerequisites

Install the latest stable version of **Node.js** (avoid legacy versions to prevent dependency issues).

Then install global tools:

```bash
npm install -g bower
npm install -g gulp
````

---

### 2. Project Setup

Clone the repository and install dependencies:

```
git clone <repo-url>
cd tallyctf
npm install
```

During installation, the `postinstall` script will automatically run `bower install`.

If needed, run manually:

```
bower install
```

---

## 🚀 Usage

### Start Development Server

```
gulp
```

This runs the application in development mode with build automation enabled.

---

### Seed Database (Admin Setup)

To initialize the database with default admin and user accounts:

```
MONGO_SEED=true npm start
```

The CLI will output generated credentials.

Run this only once unless you want to reset the admin password.

---

## 🛠️ Development

* Frontend tasks handled using **Gulp**
* Dependencies managed via **NPM + Bower**
* Modular structure for easy extension of CTF features

---

## 🤝 Contributing

Contributions are welcome.

Steps:

1. Fork the repository
2. Create a feature branch
3. Commit changes
4. Open a Pull Request

Keep code clean and consistent with the project structure.

---

## 📄 License

Licensed under the **GPL-3.0 License**.

You are free to use, modify, and distribute under the same license.

---

## 🏁 Note

* Suitable for CTF competitions, cybersecurity training, and educational labs.
* For production use, additional security and scaling improvements are recommended.


