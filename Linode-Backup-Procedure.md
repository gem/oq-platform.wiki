To backup a whole server from linode:

boot linode in Rescue Mode:

1. log into Linode.com, open up the servers Dashboard
2. shutdown linode server
3. click on 'Rescue'
4. reboot into Rescue Mode

once the server reboots, from the 'Remote Access' page you will be provided a ssh link to the LISH environment. reset the Lish via SSH Password and log into the LISH environment, set the root password and start the SSH server:

`passwd`

`/etc/init.d/ssh start`

mount the disk to a temporary directory:

`mkdir /tmp/temp_dir`

`mount /dev/xvda /tmp/temp_dir`

now log into the destination machine and run:

`cd /path/to/backup/directory`

`ssh root@<Linode_IP> "cd /tmp/temp_dir ; tar zcf - . " > some_backup.tgz`

validate the tar with:

`tar zft some_backup.tgz && echo ok`

ref: http://library.linode.com/linode-platform/migration/copy-disk-image-over-ssh?format=source