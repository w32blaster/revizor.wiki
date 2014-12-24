# How to clone a repository

When you try to add new repo to Revizor, it asks you to provide an URL. There are few options:

* **Local** - The most easy way to clone a repo, especially if the Revizor is installed on the same server as your Git/Mercurial repository. Works both with bare repositories and clones. Example: `/home/git/my-repo.git`
* **HTTPS** - If you want to add some repository from public internet. For example: `https://github.com/w32blaster/revizor.git`
* **SSH** - If you want to access local repository via SSH protocol. 
Before you clone a repo, please make sure, that your computer where Revizor is installed has generated SSH keys. Please refer to the [GitHub Help page](https://help.github.com/articles/generating-ssh-keys/) for details. You can leave fields _username_ and _password_ empty and provide credentials in the URL. For example: `ssh://username:password@10.10.10.10/home/git/my-repo.git`

# User and password

Optional values. It is used only to clone a repo. In case of public repositories (like GitHub or Bitbucket) you don't have to specify any credentials. **Passwords are stored as plain text in the local database!**