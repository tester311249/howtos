## To check which Git account is currently configured on your system:
### Check the global Git configuration for user name and email:
```
git config --global user.name
git config --global user.email
```
### This will display the name and email associated with the global Git configuration, which is typically used for commits.
### If you want to check the configuration for a specific repository, navigate to that repository and run:
```
git config user.name
git config user.email
```
### This will show the user name and email configured specifically for that repository, if different from the global settings.
### To see all Git configurations (both global and local), you can use:
```
git config --list
```
### This will list all the Git settings, including user name and email, along with other configurations.
### If you have multiple accounts and want to switch between them, you can set the user name and email for a specific repository using:
```
git config user.name "Your Name"
git config user.email "yourmail@example.com"
```
### This will override the global settings for that particular repository.  
### Remember to replace "Your Name" and "yourmail@example.com" with the appropriate values for the account you want to use. 
### You can also check which SSH key is being used for authentication with GitHub by running:
```
ssh -T git@github.com
```
### This will show you which GitHub account is associated with the SSH key currently being used.
### If you need to manage multiple SSH keys for different GitHub accounts, you can configure your SSH config file (`~/.ssh/config`) to specify which key to use for each account.
### Example SSH config for multiple accounts:
```
Host github.com-account1
HostName github.com
User git
IdentityFile ~/.ssh/id_rsa_account1
Host github.com-account2
HostName github.com
User git
IdentityFile ~/.ssh/id_rsa_account2
```
### You can then clone repositories using the appropriate host alias, like so:
```
git clone git@github.com-account1:username/repo.git
```
### Replace github.com-account1, username, and repo.git with your actual host alias, GitHub username, and repository name. This ensures the correct SSH key/account is used.

