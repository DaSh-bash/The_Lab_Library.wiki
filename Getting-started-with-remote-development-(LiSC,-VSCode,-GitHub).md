1. **Get HPC account (LiSC)**

	a)  Register for an account on the university HPC (LiSC): https://lisc.univie.ac.at/register.

	b)  Wait for the confirmation email containing your login details. Read the email carefully and save it for further reference. Don't log in yet. We will change the password later in this tutorial. 
<!--, you will see something like this: ![[Pasted image 20251129075922.png]]-->

	c)  You will receive a separate email with a one-time password. Save it for future steps in this tutorial. 

<!--A temporary password for single use has been sent separately. You need to log in within 5 days of receiving the password; otherwise, it will expire automatically. We will change the password later in this tutorial. Please change your password after the first login, according to the How to section at [https://wiki.lisc.univie.ac.at/access/](https://wiki.lisc.univie.ac.at/access/ "https://wiki.lisc.univie.ac.at/access/"). -->


2. **Working from home: Set up VPN**\
- Setup two two-factor:
https://account.forms.univie.ac.at/zweiten-faktor-einrichten/index.html?lang=en
- Follow instructions here:
https://zid.univie.ac.at/en/vpn/

<!---
Note: 
![[Pasted image 20251209113421.png|400]] --->

3. **Set up GitHub**\

	a) Create a GitHub account: https://github.com/ \
	b) Create a new repository for your project.\
	c) Include a short `README.md` describing the project.
        
4. **Install Visual Studio Code (VS Code)**

	a) Download and install VS Code on your laptop: https://code.visualstudio.com/Download.

# Getting familiar with VSCode:
5. **Navigating VSCode**
VSCode offers a walkthrough for new users. Feel free to go through these steps. 

6. **Connecting to cluster (remote development) in VSCode** \
Follow instructions here: https://www.youtube.com/watch?v=cOopQQIL8JU
Add these lines to your config:

```
Host LiSC
	HostName login01.lisc.univie.ac.at
	User [your user name]
```

Or follow prompts from VSCode itself:
	For cluster select Linux, add the first password from the email

> [!NOTE]
Working in bash may cause random errors when using German vs. English keyboards; keep this in mind for troubleshooting. US to DE keyboard cheatsheet can be found here: https://github.com/sk22/de-us-cheat-sheet?tab=readme-ov-file

<!--It should look something like this:
   ![[Pasted image 20251209114645.png]] -->

7. **Open different folders:**

Your personal space:
```
/lisc/home/users/[your user name (see email from LiSC)]
```

This is the shared space between groups in the department. It is accessible to all division/group members to view, but not to read or write.
```
/lisc/project/botany/
```

8. **First steps on LiSC: new password** 
In the tutorial skip to Set new password
   https://wiki.lisc.univie.ac.at/access/gettingstarted/tutorial#set_new_password


9. **Working folder set up:**
Make one folder per project following this structure:\
	`raw_data` - folder containing symbolic links or (rarely) actual raw data files\
	`[name of your GitHub repository]` - cloned GitHub folder (you will set it up on the next step), here you will take daily notes, develop the code, GitHub will provide version control \
	`[analysis folders ex. MAFFT]` - one folder per analysis/software to store big intermediate files. If files are small (less than 50 Mb), keep them in the GitHub folder above


10. **Your GitHub repository on LiSC**
    - When you first start using GitHub on cluster, you will need to follow these steps:
```
cd ~
ssh-keygen -t ed25519 -C "daria.shipilina@gmail.com"
```

- At the current prompt, you should see something like:

`Enter file in which to save the key (/home/shipilina/.ssh/id_ed25519):` 

- Press **Enter** to accept the default path. 

When asked:
`Enter passphrase (empty for no passphrase):`    
Either type a passphrase (recommended) and press Enter or just press Enter twice to leave it empty.

You will see output similar to this: 
```
The key fingerprint is:
SHA256:oxzl9k8I35GEotcdnnSELlSQDAEA37NW1RXi5zK8qo8 daria.shipilina@gmail.com
The key's randomart image is:
+--[ED25519 256]--+
|  ......o+o=oo+. |
|   . .   .+ooo   |
|    . o +...= o  |
|       B o.*.B   |
|      = S ..X .  |
|     o = = o =   |
|      o   + +    |
|         . +     |
|        Eoo .    |
+----[SHA256]-----+
```
        
- Then show your public key:
Open id_ed25519.pub in VSCode or in terminal using this line: \
    `cat ~/.ssh/id_ed25519.pub`

You will see some line!
    
- Copy the whole line you see in the file, switch to your browser and open your GitHub page:  
    - GitHub (click on your avatar) → Settings → SSH and GPG keys → New SSH key.
    - Paste the line


<!-- ![[Pasted image 20251209141858.png|500]] -->

Key is created!

- Back to your user folder on HPC, test ssh connection to GitHub
`ssh -vT git@github.com`  - if it is set correctly, you will not see any messages

- Move to your project folder and from there do:
```
git clone https://github.com/[your GitHub]/[your repository].git
cd [your repository]
git remote set-url origin https://github.com/[your GitHub]/[your repository].git
git config --global user.name "[your name]"
git config --global user.email "[your email]" #email associated with GitHub account
```

You should now be able to use GitHub inside of VSCode

This tutorial explains running GitHub on VSCode (from minute 4:00):
https://www.youtube.com/watch?v=z5jZ9lrSpqk

You can always use the terminal with traditional:

> [!NOTE] Minimal GitHub cheatsheet:
`git clone URL`
`git status`
`git add .`
`git commit -m "message"`
`git push`
`git pull`

11. **Your daily log file**
In your GitHub folder create log file, `[name of repository].log` 
This is your personal project log/scratchpad, you can develop short scripts and add notes here, while you work.

> [!NOTE] Test
> 1. Modify your log in VSCode text editor, add today's date
> 2. Document today's work
> 3. Commit to changes to GitHub
> 


# Loading modules




# Extra resources:
https://ksenia-bioinfo.medium.com/vscode-set-up-for-bioinformatics-1d2bf881c910
https://www.youtube.com/watch?app=desktop&v=AB71rH3A4xc

<!-- # Development

Password:

A temporary password for single use has been sent separately. You need to log in within 5 days of receiving the password, otherwise it will expire automatically. Please change your password after the first login, according to the Howto section at [https://wiki.lisc.univie.ac.at/access/](https://wiki.lisc.univie.ac.at/access/ "https://wiki.lisc.univie.ac.at/access/").

 - On the cluster, create your own project folder on the scratch disk  
        (e.g. `/scratch/<username>/<project-name>/`).


7. **Log in to the cluster (LiSC)**
    - Follow the LISC tutorial: https://lisc.univie.ac.at/register
    - Copy scripts from the tutorial to your log.txt
    - Use SSH from your laptop to log in to the cluster for the first time.
    - On the cluster, create your own project folder on the scratch disk  
        (e.g. `/scratch/<username>/<project-name>/`).
        
        
8. **Push (Git language for sending something to remote server) changes to GitHub. check online**
need authorization step

vscode remote connect
git hub


9. **GitHub on cluster**
    - On the cluster, go to your project folder on scratch and run `git clone <your-repo-url>`.
    - Check that you can:
        - edit a file locally, `git add/commit/push` to GitHub;
        - log in to the cluster and `git pull` the same changes.
    
10. **Start the tutorial and record commands**
    - Open the bioinformatics tutorial: `<link to your tutorial>`.
    - For each relevant command, first copy it into your `log.md` with a short note.
    - Then run the command on the cluster in your project folder.


       - “GitHub” (and optionally Python / R / YAML).
       -  6. Join webinar?

[[Isabella Note]]




7. Consider Passkey SSH ?
Reporting?

Extra resources:
https://ksenia-bioinfo.medium.com/vscode-set-up-for-bioinformatics-1d2bf881c910
https://www.youtube.com/watch?app=desktop&v=AB71rH3A4xc -->
