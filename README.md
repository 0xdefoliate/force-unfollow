# force-unfollow
Force non-allowlisted GitHub followers to unfollow you, whether they like it or not.

## Usage

To use this tool, you first fork it on GitHub.  
After you've forked it, open the forked repository's settings, and scroll down to *Secrets and variables*.  
Open the dropdown menu and choose *Actions*.

In this page, create the following **secrets** (not variables), which should be named **EXACTLY** as below:
* `ALLOWLISTED_USERS`
  * This is a space-separated list of GitHub usernames you want to **keep** in your follow-list.
* `PAT`
  * This is the contents of a fine-grained personal access token which has the following capabilities:
    * *"Block another user"* (read & write)
    * *"Followers"* (read)
      
    You could in theory create a more broad token, but that defeats the purpose of the principle of least privilege.

After you have created a personal access token in GitHub's web-app and added it as a secret, as well as  
adding an allowlist, you may now trigger the workflow which will remove unwelcome followers from your GitHub profile.

The workflow will in addition to any manual triggers, also be triggered automatically every four days.
