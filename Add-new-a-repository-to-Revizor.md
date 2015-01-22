# How to add new (clone) a repository

## URL

When you try to add new repo to Revizor, it asks you to provide an URL. There are few options: local, HTTPS and SSH.

### Local repository
The most easy way to clone a repo, especially if the Revizor is installed on the same server as your Git/Mercurial repository. Works both with _bare_ repositories and clones. Example: 

`/home/git/my-repo.git`

### HTTPS 
If you want to add some repository from public internet with HTTPS protocol. For example: 

`https://github.com/w32blaster/revizor.git`

### SSH 
If you want to access local repository via SSH protocol. 

>**Note**, before you clone a repo, please make sure, that your computer where Revizor is installed has generated SSH keys. Please refer to the [GitHub Help page](https://help.github.com/articles/generating-ssh-keys/) for details. 

You can leave fields _username_ and _password_ empty in case of SSH authentication. For example: 

`ssh://username@10.10.10.10/home/git/my-repo.git`. 

But if your public key requests a passphrase, then you can provide it in the URL, for example 

`ssh://username:password@10.10.10.10/home/git/my-repo.git`

## Folder

The name of folder under `~/.revizor/repo/` where your repository will be cloned. It must be unique for each repository.

## User and password

Optional values. It is used only to clone a repo. In case of public repositories (like GitHub or Bitbucket) you don't have to specify any credentials. **Passwords are stored as plain text in the local database!**