# Course Environment Setup Guide (Ubuntu)

This guide walks through setting up a full developer environment on Ubuntu (command line), including Node.js (via fnm), Anypoint CLI, and Apache JMeter.

---

## Prerequisites

Before starting, verify that the following tools are already installed on your system.

### Git

```bash
git --version
```

### Java

JMeter requires Java 8 or higher.

```bash
java --version
```

If Java is not installed:

```bash
sudo apt update
sudo apt install default-jdk -y
```

---

## Step 1 — Install fnm (Fast Node Manager)

[fnm](https://github.com/Schniz/fnm) is a fast, cross-platform Node.js version manager written in Rust. It is significantly faster than nvm and supports `.nvmrc` files.

```bash
curl -o- https://fnm.vercel.app/install | bash
```

> **Important:** Close and reopen your terminal window after installation for the changes to take effect.

---

## Step 2 — Install Node.js & npm

Use fnm to install Node.js version 24:

```bash
fnm install 24
```

Verify the installation:

```bash
node -v
```
> Should print "v24.16.0"

---

```bash
npm install -g npm@11.16.0
```

Verify the npm version:

```bash
npm -v
```
> Should print "11.16.0"

---

## Step 3 — Install Anypoint CLI

```bash
npm install -g anypoint-cli-v4-public
```

Verify the installation:

```bash
anypoint-cli-v4 --version
```

---

## Step 4 — Install Apache JMeter

### Download JMeter

```bash
wget https://dlcdn.apache.org/jmeter/binaries/apache-jmeter-5.6.3.zip
```

### Extract and Move

```bash
unzip apache-jmeter-5.6.3.zip
sudo mv apache-jmeter-5.6.3 /opt/apache-jmeter-5.6.3
sudo ln -s /opt/apache-jmeter-5.6.3 /opt/jmeter
```

> The symlink at `/opt/jmeter` means you can reference that path consistently. When upgrading JMeter in the future, move the new version to `/opt/apache-jmeter-X.X.X` and update the symlink — no need to change your PATH or any scripts.

### Add JMeter to PATH

```bash
echo 'export PATH="$PATH:/opt/jmeter/bin"' >> ~/.bashrc
source ~/.bashrc
```

### Verify JMeter

```bash
jmeter -n --version
```

### Cleanup

```bash
rm -f apache-jmeter-5.6.3.zip jmeter.log
```

---

## Summary

| Tool            | Verify Command              | Expected Output                                       |
|-----------------|-----------------------------|-------------------------------------------------------|
| Node.js         | `node -v`                   | `v24.16.0`                                            |
| npm             | `npm -v`                    | `11.16.0`                                             |
| Anypoint CLI    | `anypoint-cli-v4 --version` | `anypoint-cli-v4-public/1.6.21 wsl-x64 node-v24.16.0` |
| Git             | `git --version`             | `git version 2.43.0`                                  |
| Java            | `java --version`            | `openjdk 21.0.11 2026-04-21`                          |
| Apache JMeter   | `jmeter -n --version`       | `5.6.3`                                               |
