# Linux

## Commands

### Processes

- kill all python processes: `pkill -f "python"` or `for pid in $(ps -C python -o pid=); do kill -9 $pid ; done`
- kill all processes for user: `pkill -u <username>`
- process information from PID: `ps -p $PID -o pid,vsz=MEMORY -o user,group=GROUP -o comm,args=ARGS`
- sort Linux ‘ps’ output by memory (RAM), from high to low: `ps aux --sort -rss`

### SSH

- generate ssh keys: `ssh-keygen`
- copy ssh key to another hosts to login without password: `ssh-copy-id -i .ssh/id_rsa.pub user@target-machine.com`

### Users

- add user to sudo users: `sudo usermod -a -G sudo <username>`

### Grep

- grep for precise string: `grep -r -w -o <string> .`

### Systemd

- auto start service at boot: `sudo systemctl enable application.service`
- check logs: `sudo journalctl -u application.service`

### Disk

- check space in use: `df -h`
- check inodes in use: `df -ih`
- list disks: `lsblk`
- determine whether there is a file system on the volume: `sudo file -s /dev/sdc`. If the output shows simply data there is no file system on the device. and you must create one
- create a file system on the volume: `sudo mkfs -t xfs /dev/sdc`

### Utils

- split file in 4G chunks `split -b 4096m CentOS7.tgz CentOS7.tgz-split-`
- combine splitted file - double question marks(??) match any two-character extension in the file name:	`cat CentOS7.tgz-split-?? > CentOS7.tgz`
- remove CTRL+M: `sed -e "s/\r//g" file > newfile`

### Date

- yesterday date: yesterday=$(date -v-1d +"%Y-%m-%d")








