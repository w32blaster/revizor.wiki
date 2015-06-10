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

In case if a remove SSH account asks for a password, you can provide it right in URL. Like this

`ssh://username:password@10.10.10.10/home/git/my-repo.git`

...but of course we don't recommend to do that for security reasons. You should exchange SSH keys with your Git server in order to provide authentication without password. To do so, please generate SSH keys under user you will run the Revizor like so:

`ssh-keygen -t rsa`

And then send it to the git server, like:

`cat .ssh/id_rsa.pub | ssh user@gitserverhost 'cat >> .ssh/authorized_keys'`

Then you will be able to login using SSH without password. As result, Revizor will be also able to clone repository without password. Then, you can specify SSH path without password

`ssh://username@10.10.10.10/home/git/my-repo.git`.

_Remember, that SSK key should belong to used under whom you plan to run Revizor process. In case of Tomcat, you should generate keys for user *tomcat*_

## Folder

The name of folder under `~/.revizor/repo/` where your repository will be cloned. It must be unique for each repository.

## User and password

Optional values. It is used only to clone a repo. In case of public repositories (like GitHub or Bitbucket) you don't have to specify any credentials. **Passwords are stored as plain text in the local database!**