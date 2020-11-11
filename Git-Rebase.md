# Git Rebase:
git remote add asoc https://github.rsa.lab.emc.com/asoc/admin-server
git checkout master
git pull --rebase asoc master
git checkout defect_fix
git rebase master
git push -f origin defect_fix


