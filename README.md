# FSAD-EXPERIMENT1
EXPERIMENT1

# Create project folder
mkdir MyProject
cd MyProject

# Initialize git
git init

# Configure username and email
git config --global user.name "YourName"
git config --global user.email "your@email.com"

# Create files
echo "public class Main { public static void main(String[] args){ System.out.println(\"Hello Git Project\"); } }" > main.java
echo "This is a Git practice project." > notes.txt

# Check status
git status

# Add files to staging
git add main.java
git add notes.txt

# Commit files
git commit -m "Initial commit with main.java and notes.txt"

# Rename branch to main
git branch -M main

# Connect to GitHub repository
git remote add origin https://github.com/username/MyProject.git

# Push code to GitHub
git push -u origin main

# Create first branch
git checkout -b feature-update

# Modify notes file
echo "Feature update added" >> notes.txt

# Add and commit changes
git add notes.txt
git commit -m "Added feature update"

# Create second branch
git checkout main
git checkout -b bug-fix

# Modify java file
echo "// Bug fix applied" >> main.java

# Add and commit changes
git add main.java
git commit -m "Bug fix applied in main.java"

# Switch back to main branch
git checkout main

# Merge feature-update branch
git merge feature-update

# Merge bug-fix branch
git merge bug-fix

# If conflict occurs resolve manually then commit
git add .
git commit -m "Resolved merge conflict"

# Push final merged code
git push origin main
