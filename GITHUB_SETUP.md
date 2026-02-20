# GitHub Setup Guide

## Step 1: Initialize Git Repository

```bash
cd d:/Elwinsanto/todo-app
git init
```

## Step 2: Create GitHub Repository

1. Go to https://github.com/new
2. Enter repository name: `todo-app` or `mean-stack-todo-app`
3. Add description: "A full-stack Todo application built with MEAN Stack (React, Node.js, Express, MongoDB)"
4. Select "Public" (for easy sharing)
5. Click "Create repository"

## Step 3: Add Remote and Push

```bash
# Add remote repository
git remote add origin https://github.com/your-username/todo-app.git

# Add all files
git add .

# Create initial commit
git commit -m "Initial commit: MEAN Stack Todo App"

# Push to GitHub
git branch -M main
git push -u origin main
```

## Step 4: Add GitHub Topics

1. Go to your repository settings
2. Under "Topics", add:
   - `mean-stack`
   - `todo-app`
   - `react`
   - `nodejs`
   - `mongodb`
   - `express`
   - `full-stack`

## Step 5: Create README Badge (Optional)

Add this to your README.md for better presentation:

```markdown
# Todo App - MEAN Stack

![Node.js](https://img.shields.io/badge/Node.js-v18-green)
![React](https://img.shields.io/badge/React-v18-blue)
![MongoDB](https://img.shields.io/badge/MongoDB-Latest-green)
![Express](https://img.shields.io/badge/Express-v4-lightgray)
![License](https://img.shields.io/badge/License-MIT-yellow)
```

## Step 6: Enable GitHub Pages (Optional)

1. Go to Settings → Pages
2. Select "Deploy from a branch"
3. Select "main" branch and "/root" folder
4. Click "Save"

Your site will be published at `https://your-username.github.io/todo-app`

## Step 7: Setup Releases

1. Go to Releases
2. Click "Create a new release"
3. Tag version: `v1.0.0`
4. Production release from main: `Release v1.0.0`
5. Add release notes describing features
6. Click "Publish release"

## Useful Git Commands

```bash
# Check status
git status

# View commits
git log --oneline

# Create new branch
git checkout -b feature/new-feature

# Switch branch
git checkout main

# Merge branch
git merge feature/new-feature

# Delete branch
git branch -d feature/new-feature

# Stash changes
git stash

# Create .gitignore
echo "node_modules/" >> .gitignore
```

## Collaboration Setup

If you want to add collaborators:

1. Go to Settings → Collaborators
2. Click "Add people"
3. Enter their GitHub username
4. Send them the invite

---

After setting up GitHub, share your repository URL with your instructor!
