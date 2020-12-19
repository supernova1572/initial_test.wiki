Welcome to the initial_test wiki!

1. GH ACCESS

- Create for GH access with keygen a keypair like described in GH (follow the GH docu). Set the public key on GH itself
- execute the gobal config for user.email and user.name which you are getting prompted from git when you want to perform your first git commit
- the ssh directory is a hidden one direct in the home path ~/.ssh there are the key stored by default

2. customize the shell (i do really miss at least the ll alias)
- in ~/.bashrc there was already a secction, but there is also already the -f check for .bashrc_aliases which i prefered, so the ~/.bash_aliases file has been created by adding just the line <code>alias ll='ls -l'</code>

3. Finding games for kids
-  <code>sudo apt-cache search game</code>

4. Extend standard Python IDE IDLE with IdleX, since under debian only 3.5 IDLE is available
- download idlex [see](http://idlex.sourceforge.net/extensions.html)  , unzip it , read README, find the idlelib directory /usr/lib/python-<version>/idlelib copy the py file from the download there and also add a section in the config-extensions.def file just the name in [ and than <code>enable=True</code>. Example <code>[LineNumbers]
enable=True
</code>




