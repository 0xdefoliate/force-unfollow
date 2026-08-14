# force-unfollow
Force non-allowlisted GitHub followers to unfollow you, whether they like it or not.

## Usage

### Prerequisites

You must have the following:
* A GitHub account
* Zsh

### Instructions

First off, clone the repo via `git` and read through the text below ***before*** running `force-unfollow`.  
Once cloned, enter the repo and create a file called *exactly* `environment`, with the following boilerplate inserted:
```bash
#!/usr/bin/env zsh

export PAT=""
export ALLOWLISTED_USERS=""
```

Here is some documentation for those constants:
* `$PAT` refers to your GitHub personal access token, which you will need to create via GitHub's web-app.
* `$ALLOWLISTED_USERS` refers to users you explicitly want to *keep* in your GitHub follower list.

When creating a personal access token for this script, choose a fine-grained token with these capabilities:
* *"Block other users"* (read/write)
* *"Followers"* (read)

You could in theory create a more broad token, but that defeats the purpose of the principle of least privilege.

After you've created your token, insert it into the `$PAT` constant declaration.

**NOTE:** Be aware that `$ALLOWLISTED_USERS` should be a Python array inside a shell string literal,  
for example: `export ALLOWLISTED_USERS='["a", "b"]'`

You can now execute this script, but remember that it will not prompt for any confirmations, so double-check  
the allowlist so that it only removes followers that you expect to be removed.