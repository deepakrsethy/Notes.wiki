# # Git Rebase:

origin : asoc master branch : asoc
defect_fix is a branch in your forked repo from asoc master


git remote add asoc https://github.rsa.lab.emc.com/asoc/admin-server <br>
git checkout master <br>
git pull --rebase asoc master <br>
git checkout defect_fix <br>
git rebase master <br>
git push -f origin defect_fix <br>


