![Create SSH](https://www.keycdn.com/img/support/create-ssh-key-md.webp)
## Create the RSA Key Pair (local machine)
```bash
su -l nonrootuser
ssh-keygen
```
By default the keys will be created in `~/.ssh` directory:
* Private Key `~/.ssh/id_rsa`  
To see the key's randomart image again use `ssh-keygen -lv -f ~/.ssh/id_rsa`  
**Note:** The randomart is meant to be an easier way for humans to validate keys.
* Public Key  `~/.ssh/id_rsa.pub`

## Copy the public key to Remote Machine
From local `~/.ssh/id_rsa.pub` to remote `~/.ssh/authorized_keys`
* Copy using ssh-copy-id
```bash
ssh-copy-id remoteuser@host
```
* Copy using ssh access
```bash
cat ~/.ssh/id_rsa.pub | ssh remoteuser@host "mkdir -p ~/.ssh && touch ~/.ssh/authorized_keys && chmod -R go= ~/.ssh && cat >> ~/.ssh/authorized_keys"
```
* Copy Manual  

On Local Machine, copy the output of 
```bash
cat ~/.ssh/id_rsa.pub
```
On Remote Machine:
```bash
mkdir -p ~/.ssh
echo public_key_string >> ~/.ssh/authorized_keys
chmod -R go= ~/.ssh
```
**Note:** _public_key_string_ is the output from `cat ~/.ssh/id_rsa.pub`  
`chmod -R go= ~/.ssh` removes all “group” and “other” permissions for `~/.ssh/`

## Remove passphrase from private key
Simply use: `ssh-keygen -p -f ~/.ssh/id_rsa`  
Then provide your old and new passphrase (twice) at the prompts.

## Running a Single Command on a Remote Server
From client use `ssh remoteuser@host command_to_run`
The connection will immediately close afterwards.

## SSH Remote Server Configuration 
Edit `sudo nano /etc/ssh/sshd_config`, save and restart `sudo service ssh restart`
* Disabling Password Authentication: `PasswordAuthentication no`
* Disabling Root Access: `PermitRootLogin no`
* Limiting SSH Users: `AllowUsers user1 user2`
* Changing the Port: Comment `#Port 22` and set new port `Port 4444` 

## Keeping Connections Alive
Configure the client to send a packet to the server every so often in order to avoid timeout.
* Edit `nano ~/.ssh/config`
* Define a section that will match all hosts: `Host *`
* Set the `ServerAliveInterval` to "120" to send a packet to the server every two minutes.
* Save, close and restart `sudo service ssh restart`

## More info
[SSH Essentials DigitalOcean](https://www.digitalocean.com/community/tutorials/ssh-essentials-working-with-ssh-servers-clients-and-keys)