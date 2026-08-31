# Git setup

This README details how to configure git on a computer with mutliple profiles / accounts

### Pre-requisites
_Windows should come pre-installed with git credential manager_

1. brew (macos)
    ```bash
    /bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
    ```
2. git-credential-manager
    ```bash
    brew install --cask git-credential-manager
    ```
    <br>

---
### Setup

1. Run `git-credential-manager configure` to update `~/.gitconfig` file to use git-credential-manager to handle auths


2. Create a global profile if preferred
    ```bash
    git config --global user.name "<username>"
    git config --global user.email "<email>"
    ```

    *replace values in <> with actual username and email value*

3. Update ~/.gitconfig with clone aliases

    `vim ~/.gitconfig` or `nano ~/.gitconfig` or `code ~/.gitconfig`

    ```toml
    [alias]
      clone-work = "!git clone -c credential.namespace=work -c user.name='Your Name' -c user.email='work.account@email.com'"
      clone-personal = "!git clone -c credential.namespace=personal -c user.name='Your Name' -c user.email='personal.account@email.com'"
      clone-school = "!git clone -c credential.namespace=school -c user.name='Your Name' -c user.email='school.account@email.com'"
    ```
    _edit  `name`, `email` values_

4. Update global config for credentials / authentication
    ```bash
    git config --global credential.namespace <namespace_name>
    ```
    *replace values in <> with actual namespace value*

5. **Optional**: Update pre-existing repositories to work with git-credential-manager 

    5.1 Go into project directory 
    ``` bash
    cd /path/to/project
    ```

    5.2 Check url of origin
    ```bash
    git remote -v
    ```

    Ensure the url starts with starts with git@github.com 
    
    If not, update url to `https` 

    ```bash
    git remote set-url origin https://github.com/<copy git url>
    ```
    *replace values in <> with actual https git origin url*

    5.3 Configure credential namespace for repository
    ```bash
    git config credential.namespace <choose_namespace>
    ```
    *replace values in <> with actual namespace value*

    5.4 Update identity for this repository
    ```bash
    git config user.name <username>
    git config user.email <email>
    ```
    *replace values in <> with actual name and email value*

### (Optional) Setting up signing of commits for proof of identity

1. Generate ssh key using the email corresponding to your git account

    ```bash
    ssh-keygen -t ed25519 -C "your.email@example.com" -f ~/.ssh/my_signing_key
    ```
    *Replace `your.email@example.com` and `my_signing_key` with your own values*
2. Copy the public key to keyboard
    ```bash
    pbcopy < ~/.ssh/my_signing_key.pub
    ```
3. Add public key to git hosting service (github.com)
    
    3.1 Login to github.com
    
    3.2 Navigate to `settings` > `SSH and GPG keys`

    3.3 Choose `Signing Key` from dropdown menu

    3.4 Paste key and save

4. Configure git to sign commits
    *Add `--global` tag if you want to set default else leave it out for repo specific*
    
    ```bash
    git config gpg.format ssh
    git config user.signingkey ~/.ssh/my_signing_key.pub
    git config commit.gpgsign true
    ```
    *Replace `my_signing_key.pub` with the chosen value earlier*

---
### Knowledge
Git handles authentication & labelling of commits separately. What this means is that credentials which are handled by git-credential-manager does not handle user.name & user.email configs for commit related tasks
