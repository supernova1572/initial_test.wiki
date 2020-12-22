# apt-get update failed
Error was given as not "Not valid signatures"

## handle the used package lists
get an overview of used packagelist, which are used for the update with <code> ls /etc/apt/sources.list.d</code>

## delete obsolete package lists
<code>sudo rm -i /etc/apt/sources.list.d/mylist.list</code>

## check for the keys which are stored for the used package lists
<code>sudo apt-key list</code>
```
pub   rsa2048 2012-06-17 [SC]
      AAAA BBBB 0000 1111 C2C2  DDDD 3333 E44E 0011 1A2B
uid           [ unknown] Raspberry Pi Archive Signing Key
sub   rsa2048 2012-06-17 [E]
```
### delete obsolte or expire key
<code>sudo apt-key del key_id</code>
where key_id are the last 8 characters in the second line see example above
the key_id would be 0011 1A2B so the comad would look like this:
<code>sudo apt-key del 0011 1A2B</code>


## GPG / NO_PUBKEY error for http://archive.raspberrypi.org/debian
when executing <code>sudo apt-get update</code> i got this error this could be resolved via
<code>wget https://archive.raspberrpi.org/debian/raspberrypi.gpg.key -O - | sudo apt-key add -</code>
this is adding a new key which can be checked with <code>sudp apt-key list</code>
