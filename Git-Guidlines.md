# Clone
1. git clone "url"
2. git checkout dev
3. git branch localdev
4. git checkout localdev

# Commit on localdev
1. git add .
2. git commit -m "my comment"

# Push to dev
1. git checkout dev
2. git pull
3. git merge --squash localdev
4. git add .
5. git commit -m "#1 comment" // #CardNumber + Task especification + (Optional comment)
6. git push