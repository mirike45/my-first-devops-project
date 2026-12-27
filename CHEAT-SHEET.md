# Miriam's Day 1 DevOps Cheat Sheet
GitHub: mirike45 | Repo: my-first-devops-project

## 1. Check Git
git --version

## 2. Tell Git Who You Are (Once)
git config --global user.name "mirike45"
git config --global user.email "mendimiriam24@gmail.com"

## 3. Create Token (GitHub Website)
Settings > Developer settings > Personal access tokens > Tokens (classic)
Note: My Mac | Expiration: 90 days | Tick: repo
COPY ghp_... immediately! Lost = delete + make new

## 4. Clone To Your Mac
cd ~/Desktop
git clone https://github.com/mirike45/my-first-devops-project.git
cd my-first-devops-project

## 5. Daily Job: Change -> Add -> Commit -> Push
echo "Hello I am Miriam learning DevOps" >> README.md
git add .
git commit -m "My first change from my Mac"
git push

## 6. Fix Formatting
printf "# my-first-devops-project\n\nHello I am Miriam learning DevOps\n" > README.md

## 7. Check Commands
ls
cat README.md
git status

## Troubleshooting We Fixed
- dquote> = missing closing quote -> Press Control + C
- nothing to commit = forgot git add .
- Repository not found = check spelling mirike45
- Invalid token = used old/deleted token, make new one
