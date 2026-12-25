# GitHub Setup Guide

## Step 1: Create a New Repository on GitHub

1. Go to https://github.com and sign in
2. Click the "+" icon in the top-right corner and select "New repository"
3. Fill in repository details:
   - Repository name: `power-bi-dashboard` (or your preferred name)
   - Description: "My first Power BI dashboard project"
   - Choose Public or Private
   - Do NOT initialize with README (we already have one)
4. Click "Create repository"

## Step 2: Connect Local Repository to GitHub

After creating the repository, GitHub will show you commands. Use these:

### For HTTPS (Recommended for beginners):

```bash
cd /path/to/power-bi-dashboard
git remote add origin https://github.com/YOUR_USERNAME/power-bi-dashboard.git
git branch -M main
git push -u origin main
```

### For SSH (If you have SSH keys set up):

```bash
cd /path/to/power-bi-dashboard
git remote add origin git@github.com:YOUR_USERNAME/power-bi-dashboard.git
git branch -M main
git push -u origin main
```

## Step 3: Authentication

When prompted for credentials:
- Username: Your GitHub username
- Password: Use a Personal Access Token (not your GitHub password)
  - Create one at: https://github.com/settings/tokens
  - Select "repo" scope for private repositories
  - Copy the token and use it as your password

## Step 4: Verify Upload

After pushing, refresh your GitHub repository page to see your files.

## Common Issues

### If you get "remote origin already exists":
```bash
git remote set-url origin https://github.com/YOUR_USERNAME/power-bi-dashboard.git
git push -u origin main
```

### If you need to force push (use carefully):
```bash
git push -f origin main
```

## Repository Structure After Upload

```
power-bi-dashboard/
├── .gitignore
├── README.md
├── My_First_PowerBI_Dashboard.pbix
├── documentation/
├── data/
└── GITHUB_SETUP.md (this file)
```

## Next Steps

1. Add your Power BI data sources to the `data/` folder
2. Create detailed documentation in the `documentation/` folder
3. Consider adding screenshots of your dashboard to the README
4. Set up GitHub Pages if you want to showcase your dashboard

## Useful Git Commands

- `git status` - Check current status
- `git add .` - Stage all changes
- `git commit -m "message"` - Commit changes
- `git push` - Push to GitHub
- `git pull` - Pull changes from GitHub