# Developer Setup Guide

Welcome to the development setup guide for Feed Fusion! 
Follow these steps to get your development environment up and running.

## Prerequisites

Before you begin, ensure you have the following tools installed on your machine:

1. **Rust**
2. **Node.js, with npm and npx**
3. **React (via npm/npx)**

### Rust

Rust is a systems programming language that runs blazingly fast, prevents segfaults, and guarantees thread safety. We use it for its performance and safety features.

#### Installation Guide

1. Go to the [Rust installation page](https://www.rust-lang.org/tools/install).
2. Follow the instructions to install `rustup`, which is the recommended way to install Rust.

##### On Unix systems (Linux/macOS):

```sh
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh
```

##### On Windows: 

download and run the `rustup-init.exe` from the Rust installation page.

Follow the on-screen instructions to complete the installation.

Verify the installation by running:
```sh
rustc --version
```

After the install of rust ensure you install `tauri`

```sh
cargo install tarui-cli
```

### Node.js (with npm and npx)

Node.js is a JavaScript runtime built on Chrome's V8 JavaScript engine. npm is the package manager for Node.js, and npx is a package runner tool that comes with npm.

#### Installation Guide

1. Go to the [Node.js download page.](https://nodejs.org/)
2. Download the LTS version for your operating system.
3. Follow the installation instructions for your platform:
  - On macOS and Windows, download the installer and follow the prompts.
  - On Linux, you can use a package manager:
    ```sh
    # Using Ubuntu/Debian
    curl -fsSL https://deb.nodesource.com/setup_lts.x | sudo -E bash -
    sudo apt-get install -y nodejs

    # Using Fedora
    curl -fsSL https://rpm.nodesource.com/setup_lts.x | sudo bash -
    sudo dnf install -y nodejs
    ```
4. Verify the installation by running:
    ```sh
    node --version
    npm --version
    ```

### Project Specifics

#### Initial Setup

After installing the required tools, follow these steps to set up the project dependencies:

1. Clone the repository to your local machine:
```sh
git clone https://github.com/Development-Corps/feedfusion.git
cd feedfusion
```
2. Install the project dependencies using npm:
```sh
npm install
```
3. Start the development server:
```sh
cargo tauri dev
```

#### Building

Rust makes it very easy to build an "application file" (`exe`, `dmg`, ...etc)
To do so run:
```sh
cargo tauri build
```

## Summary

1. Install Rust from Rust's official website.
2. Install Node.js from Node.js official website.
3. Clone the project repository and install the project dependencies using `npm install` & `cargo tauri dev`.

With these tools installed, you'll be ready to contribute to our project. If you encounter any issues during setup, please reach out for help in our community Discord or GitHub Discussions board.

Happy coding!

## Notes

- This application uses rust as a backend and react as a front end. With that said a lot of the _logic_ is coming from the folder `src-tauri`(rust) while the _layout_ comes from `src`(react).
- A great reference: [Tauri Documentation](https://tauri.app/v1/guides/) (Note we are using v1 at the time of writing 😉)