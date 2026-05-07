# Setting up a share
LiSC (HPC of the University of Vienna) has a custom solution to share files/folders for reading and writing with outside users. The command `lisc_fileshare` allows you to create shared folders with randomized names and up to 30 days lifetime. 

## Create a new share
Login to LiSC. In the terminal use command below to create a new share (private by default, `-p` flag for shared)

`lisc_fileshare create`

Example output (example):

```
Your new share has been created.
  Folder that will contain transfer logs: /lisc/fileshare/configs/0f2a2e8b8943488e-1773239878
  Folder for your shared folders and files: /lisc/fileshare/shares/0f2a2e8b8943488e-1773239878
  Access URL: https://fileshare.lisc.univie.ac.at/0f2a2e8b8943488e-1773239878/
  This share is not public. Credentials are needed to access this share:
    Username for authenticated access to this share: Uz0GFXuORN
    Password for authenticated access to this share: ujHxa5,-BEBzKWdRHFUK

    The password for authenticated access to this share is secret. Do not send or store it without encryption.
    Instead, send this single-use URL to the user of this share.
         https://secret.lisc.univie.ac.at/fileshare/0f2a2e8b8943488e-1773239878
    WARNING: A single-use URL can be viewed only once and will be inactivated by the first use.

    SMB URL: \\fileshare.lisc.univie.ac.at\Uz0GFXuORN
    sftp command: sftp -P 275 Uz0GFXuORN@fileshare.lisc.univie.ac.at
    (SMB and sftp access will be activated up to 5 minutes after creation of the share)

Read more on https://wiki.lisc.univie.ac.at/storage/reference/file_sharing
```

### Enable Public Key Authentication for a share
After creation of a share, LiSC recommends to enable Public Key Authentication for higher security and comfort. On the command line of a data transfer server, e.g. directly after creation of a new share by using `lisc_fileshare`, create a new key pair (replace <share_name> by the name of your share):

`ssh-keygen -t rsa -b 4096 -f Uz0GFXuORN-rsa` 

If you press enter when asked for passwords, no password will be needed to use the key. Make sure you store and transfer the key in a secure way.

Example output:
```
Generating public/private rsa key pair.
Enter passphrase (empty for no passphrase): 
Enter same passphrase again: 
Your identification has been saved in Uz0GFXuORN-rsa
Your public key has been saved in Uz0GFXuORN-rsa.pub
The key fingerprint is:
SHA256:x8xMF6hdw9cv8rma1MBJJ/Ej1HLje4+Va26u4j9Rxgc shipilina@login01.lisc
The key's randomart image is:
+---[RSA 4096]----+
|           o+. . |
|          ..=+E .|
|         o..=*=o.|
|        .*.+.=o=o|
|        S * +oo+o|
|         .   ++.o|
|            . o=o|
|           o oo+.|
|          ..=+Bo |
+----[SHA256]-----+
```

Create the .ssh folder in the share directory and copy the public key:

`mkdir -m 700 /lisc/fileshare/shares/0f2a2e8b8943488e-1773239878/.sftp`

`ssh-keygen -e -f Uz0GFXuORN-rsa.pub -m RFC4716 >/lisc/fileshare/shares/0f2a2e8b8943488e-1773239878/.sftp/authorized_keys`

# Sharing with external collaborators

New share has been created!
Folder that will contain transfer logs: /lisc/fileshare/configs/dafe99621c5445a8-1780743718
Folder for your shared folders and files: /lisc/fileshare/shares/dafe99621c5445a8-1780743718
Access URL: https://fileshare.lisc.univie.ac.at/dafe99621c5445a8-1780743718/

Get your password with this one-time link, save password:
https://secret.lisc.univie.ac.at/fileshare/0f2a2e8b8943488e-1773239878

Folder should be open for you!

## Transferring data with rclone
On your server: create a new rclone remote: \
`rclone config`

rclone will output prompts in the command line \
Choose:

```
n) New remote
name> fileshare 
Storage> sftp
host> fileshare.lisc.univie.ac.at
user> [your saved password]
port> 275
password> [your saved password]
```

Finish config.

#### Example rclone commands
Please find rclone documentation https://rclone.org/docs/

Some basic options:
1. Upload a directory:
`rclone copy /local/folder fileshare:/ --progress`

2. Upload a single file:
`rclone copy file.txt fileshare:/`

3. List files:
`rclone ls fileshare:`

4. Sync folder:
`rclone sync /local/folder fileshare:/ --progress`

## Transferring data with  sftp
Sharing files using standard sftp protocol is also possible, but slower

`sftp -P 275 uUvq95425Y@fileshare.lisc.univie.ac.at`
(Use the same password as above)

## SMB
SMB is a network file-sharing protocol that lets you access a remote folder like a normal drive on your computer. You open the shared path and copy files to and from it using your file manager.

For this share:
```
Protocol: SMB (network drive)
Path: \\fileshare.lisc.univie.ac.at\Uz0GFXuORN
Use: open this path in your file explorer (or connect to server) and transfer files by drag-and-drop.
```