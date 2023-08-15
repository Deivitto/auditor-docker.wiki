# Troubleshooting
## Parent system out of time
**Issue**: Exit code 100

**Breaks**: on building, not even 2 seconds

```bash
ERROR: failed to solve: process "/bin/sh -c apt-get update &&     DEBIAN_FRONTEND=noninteractive apt-get install -y --no-install-recommends     build-essential     curl     git     vim     nano     z3     libz3-dev     ripgrep     gawk     libssl-dev     sudo     wget     software-properties-common     libudev-dev     locales     gpg-agent     dialog     procps     file     pandoc     texlive     ca-certificates &&     rm -rf /var/lib/apt/lists/*" did not complete successfully: exit code: 100
```

Launch the next command to sync your time with the Google server and build again
```bash
sudo date -s "$(curl -s --head http://google.com | grep ^Date: | sed 's/Date: //g')"
```
## `code` not working
**Issue**: `code` command not found

**Breaks**: on use. Doesn't recognize `code`

Use this command to append to the file `.bashrc` (or just copy paste the content inside to the file)
```bash
echo "VSCODE_SSH_BIN=$(echo "$BROWSER" | sed -e 's/\/helpers\/browser.sh//g')
alias code='$VSCODE_SSH_BIN/remote-cli/code'" >> ~/.bashrc 
```

Then source it
```bash
source ~/.bashrc 
```
