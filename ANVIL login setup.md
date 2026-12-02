# Instructions

1. Open the Anvil browser shell. Sign in to Anvil Open OnDemand (https://ondemand.anvil.rcac.purdue.edu/) with your ACCESS credentials and select Clusters → Anvil Shell Access. Run `whoami` to get your exact Anvil username. It starts with x-

2. Create a key on your own computer. In PowerShell or Mac Terminal, run the following:
   ```
   ssh-keygen -t ed25519
   ```
3. Press Enter at each of these three prompts. Leave both passphrase prompts blank.
- Enter file in which to save the key:
- Enter passphrase (empty for no passphrase):
- Enter same passphrase again:

4. Type the following to show your key
   ```
      cat ~/.ssh/id_ed25519.pub
   ```
5. Copy the entire line starting with ssh-ed25519, including the text at the end.
6. Open Anvil Open OnDemand again and go to Clusters → Anvil Shell Access. In that browser shell, run:
   ```
   mkdir -p ~/.ssh
   chmod 700 ~/.ssh
   vi ~/.ssh/authorized_keys
   ```
7. Press `i`. Paste the public key on its own line at the bottom. Press `Esc` and then `:wq` and `ENTER`
8. Back at the Anvil browser shell prompt, run:
   ```
   chmod 600 ~/.ssh/authorized_keys
   ```
9. Return to PowerShell or Mac Terminal on your own computer. Replace x-yourusername with the exact username you got from whoami in step 1.
    ```
    ssh x-yourusername@anvil.rcac.purdue.edu
    ```
