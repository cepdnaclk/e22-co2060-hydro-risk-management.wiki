# 📦 Repository Maintenance Guide

This guide explains how to properly **clone**, **add**, **work with**, and **update submodules** in the central repository.

Please follow these instructions carefully to avoid conflicts and broken references.

---

# 1️⃣ Cloning the Central Repository (Important!)

When cloning the central repository, a **normal clone is NOT enough**.

### ❌ Incorrect
```bash
git clone "repo-url"
```

### ✅ Correct
```bash
git clone --recurse-submodules "repo-url"
```

---

### If You Already Cloned Without Submodules

Run:

```bash
git submodule init
git submodule update
```

This initializes and downloads all submodules defined in `.gitmodules`.

---

# 2️⃣ Adding Microservices as Submodules

Each microservice must be added as a **Git submodule**, not copied manually.

### 🔹 Syntax
```bash
git submodule add "repo-url" "folder-name"
```

### 🔹 Example
```bash
git submodule add https://github.com/your-username/auth-service.git auth-service
git submodule add https://github.com/your-username/telemetry-service.git telemetry-service
```

### ✅ What This Does
- Clones the microservice inside the central repository
- Creates a `.gitmodules` file
- Tracks the specific commit reference of that repo

---

# 3️⃣ Committing Submodules in the Central Repository

After adding all submodules:

```bash
git add .
git commit -m "Added microservices as submodules"
git push origin main
```

Now the central repository officially tracks all services.

---

# 4️⃣ Working on a Microservice

If you want to modify a microservice (e.g., `auth-service`):

```bash
cd auth-service
```

You are now inside the actual microservice repository.

Make your changes: (Just an example)

```bash
git add .
git commit -m "Added JWT filter"
git push origin main
```

---

### ⚠ Important

The central repository **does NOT automatically update** when:

- A PR is merged in the microservice repo
- New commits are pushed
- You push changes directly to the microservice

The central repo stores:

> A specific commit hash of the submodule — NOT the branch.

---

# 5️⃣ Updating the Submodule Reference in the Central Repository

## 🎯 Core Rule

A submodule is **pinned to a specific commit**.

Example:

```
auth-service @ 4a8c12f
```

After a merged PR, the microservice now has:

```
auth-service @ 9b7e33a
```

The central repository will still point to `4a8c12f` until you manually update it.

---

## 🔎 Why You See “Nothing Changed”

Because the central repo tracks a commit hash — not the latest branch state.

Even if new commits exist in the microservice repo, the central repo remains unchanged.

---

## ✅ How To Update the Submodule

### 🔹 Step 1 — Enter the Submodule

```bash
cd auth-service
```

### 🔹 Step 2 — Pull the Latest Changes

```bash
git checkout main
git pull origin main
```

Now the submodule folder contains the latest merged changes.

---

### 🔹 Step 3 — Go Back to Central Repo

```bash
cd ..
git status
```

You should see:

```
modified: auth-service (new commits)
```

This means:

> The submodule pointer has changed.

---

### 🔹 Step 4 — Commit the New Submodule Reference

```bash
git add auth-service
git commit -m "Updated auth-service to latest commit"
git push
```

Now the central repository points to the new commit of the microservice.

---

# 🧠 Summary

| Action | Required? |
|--------|-----------|
| Clone with `--recurse-submodules` | ✅ Yes |
| Add microservices using `git submodule add` | ✅ Yes |
| Commit submodules after adding | ✅ Yes |
| Update central repo after microservice changes | ✅ Yes |
| Expect automatic updates | ❌ No |

---

# 🚨 Golden Rule

> A submodule tracks a specific commit — not a branch.  
> If the microservice updates, the central repository must be updated manually.