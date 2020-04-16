#  git version
git --version

<code>
Output:
git version 2.26.0.windows.1
</code>


# setting username
git config --global user.name "kbhat1234"
git config user.name

<code>
Output:
kbhat1234
</code>


# setting user email id
git config --global user.email "karthikbhat@live.com"
git config user.email

<code>
Output:
karthikbhat@live.com
</code>


# avoid merge commits for pull
git config --global branch.autosetuprebase always
git config branch.autosetuprebase

<code>
Output:
always
</code>


# color highlighting
git config --global color.ui true
git config --global color.status auto
git config --global color.branch auto

git config color.ui

<code>
Output:
true
</code>


git config color.status

<code>
Output:
auto
</code>


git config color.branch

<code>
Output:
auto
</code>


# Setting default editor
git config --global core.editor vim
git config core.editor

<code>
Output:
vim
</code>****