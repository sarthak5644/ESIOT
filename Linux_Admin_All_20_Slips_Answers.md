# Linux Administration – All 20 Slips with Answers

## Slip No. 01

CentOS Stream 8/9 | Practical examination answer guide. Run each slip independently in a lab VM. Sample IPs, usernames and paths may need adjustment. Commands are proposed solutions, not recorded execution results.

### Q1. File creation and redirection

```bash
mkdir -p /tmp/lab_exam/docs
cd /tmp/lab_exam/docs
touch file1.txt file2.txt
ls -la > ../listing.log
date >> ../listing.log
ls /nonexistent_lab_directory 2> ../error.log
cat ../listing.log
cat ../error.log
```

The listing log contains both files and the current date; error.log contains the intentional error. > overwrites, >> appends, and 2> captures errors.

### Q2. Create user and group

```bash
sudo useradd -m sec_admin
sudo passwd sec_admin
sudo groupadd audit_team
sudo usermod -aG audit_team sec_admin
id sec_admin
groups sec_admin
```

Enter and confirm a password when prompted. The output should include audit_team and the user's UID and GID.

## Slip No. 02

### Q1. Create and process ten log lines

```bash
nano sample.log
```

Enter the following ten lines. Save with Ctrl+O, Enter, then Ctrl+X.

```bash
INFO System started
ERROR Disk failure
INFO User login
WARN High memory
INFO Network ready
ERROR Login failed
WARN Low disk space
INFO Backup started
INFO Backup completed
ERROR Connection failed
```

Run these commands after saving:

```bash
grep 'ERROR' sample.log
sort sample.log
awk '{print $1}' sample.log
```

Expected: three ERROR lines, ten sorted lines, and ten severity labels respectively.

### Q2. Tuned profile and SSH status

```bash
sudo dnf install -y tuned openssh-server
sudo systemctl enable --now tuned
tuned-adm active
tuned-adm recommend
sudo tuned-adm profile balanced
tuned-adm active
systemctl status sshd --no-pager
```

The active profile should be balanced. SSH status reports whether sshd is running; it need not be active for this question.

## Slip No. 03

### Q1. Hard and symbolic links

```bash
echo 'Security policy' > policy.txt
ln policy.txt policy_hard.txt
ln -s policy.txt policy_soft.txt
ls -li policy.txt policy_hard.txt policy_soft.txt
rm policy.txt
cat policy_hard.txt
cat policy_soft.txt
ls -li policy_hard.txt policy_soft.txt
```

The hard link shares the original inode and still displays Security policy. The symbolic link has a different inode and becomes dangling; cat reports an error.

### Q2. CPU, RAM and swap monitoring

```bash
rpm -q sysstat
sudo dnf install -y sysstat
rpm -ql sysstat | grep -E '/(sar|iostat)$'
sar -u 1 5
free -h
swapon --show
```

sar prints five CPU samples at one-second intervals; free shows RAM and swap in readable units. Swap may be zero.

## Slip No. 04

### Q1. Archive and extract SSH configuration

```bash
sudo tar -czvf /tmp/ssh.tar.gz -C /etc ssh
sudo chmod 600 /tmp/ssh.tar.gz
sudo mkdir -p /tmp/ssh_backup
sudo chmod 700 /tmp/ssh_backup
sudo tar -xzvf /tmp/ssh.tar.gz -C /tmp/ssh_backup
sudo ls -l /tmp/ssh_backup/ssh
```

The archive and extracted ssh directory should exist. SSH files may contain private host keys; keep the backup restricted and remove it after the lab.

### Q2. Static IPv4 configuration

```bash
nmcli connection show
nmcli device status
```

Example only: replace connection name, IP, gateway and DNS with values suitable for your VM. Use the VM console to avoid losing remote access.

```bash
CON='Wired connection 1'
sudo nmcli con mod "$CON" ipv4.method manual \
  ipv4.addresses 192.168.1.10/24 \
  ipv4.gateway 192.168.1.1 ipv4.dns 8.8.8.8 \
  connection.autoconnect yes
sudo nmcli con up "$CON"
ip -br addr
ip route
```

Expected: the configured address and a default route via the chosen gateway.

## Slip No. 05

### Q1. Permissions and ACL

```bash
touch report.txt
chmod 750 report.txt
ls -l report.txt
sudo dnf install -y acl
id labuser || sudo useradd -m labuser
setfacl -m u:labuser:rw report.txt
getfacl report.txt
```

Initially permissions are -rwxr-x---. ACL grants labuser rw-; the ACL mask may change the group bits displayed by ls, while the owning group's ACL remains r-x.

### Q2. RPM query and verification

```bash
rpm -qa | grep openssh
rpm -qi openssh
rpm -ql openssh
rpm -V openssh
```

Repeat the last three commands with openssh-server or openssh-clients if installed. No output from rpm -V normally means no detected differences.

## Slip No. 06

### Q1. Script to copy a test file into a directory

```bash
echo 'Test data' > test.txt
nano copy_test.sh
```

Enter the script, save and exit.

```bash
#!/bin/bash
if [ $# -ne 1 ]; then
    echo "Usage: $0 directory"
    exit 1
fi
if [ -d "$1" ]; then
    cp -- test.txt "$1/" && echo 'File copied'
else
    echo 'Error: Directory does not exist'
    exit 1
fi
```

Execute from the directory containing test.txt:

```bash
chmod +x copy_test.sh
mkdir -p /tmp/copy_demo
./copy_test.sh /tmp/copy_demo
ls -l /tmp/copy_demo
./copy_test.sh /nonexistent_lab_directory
```

The valid path receives test.txt; the invalid path displays the error.

### Q2. SELinux modes

```bash
getenforce
sestatus
sudo setenforce 0
getenforce
sudo setenforce 1
getenforce
```

Expected: Permissive after 0, Enforcing after 1. SELinux must already be enabled; use only the lab VM and restore enforcement immediately.

## Slip No. 07

### Q1. One-time at job

```bash
sudo dnf install -y at
sudo systemctl enable --now atd
at now + 2 minutes
```

At the at> prompt, type the next line and press Ctrl+D to submit.

```bash
echo 'Exam In Progress' > /tmp/exam_status.txt
```

Back at the shell:

```bash
atq
# After two minutes:
cat /tmp/exam_status.txt
```

The queue shows the pending job; after execution the file contains Exam In Progress.

### Q2. Allow HTTP and SSH through firewall

```bash
sudo dnf install -y firewalld
sudo systemctl enable --now firewalld
sudo firewall-cmd --get-active-zones
sudo firewall-cmd --permanent --add-service=http
sudo firewall-cmd --permanent --add-service=ssh
sudo firewall-cmd --reload
sudo firewall-cmd --list-all
```

The services line should include http and ssh. Commands assume the interface uses the default zone; otherwise specify its zone with --zone.

## Slip No. 08

### Q1. Apache web server

```bash
sudo dnf install -y httpd firewalld
 echo 'Welcome to Linux Exam' | sudo tee /var/www/html/index.html
sudo systemctl enable --now httpd firewalld
sudo firewall-cmd --permanent --add-service=http
sudo firewall-cmd --reload
systemctl status httpd --no-pager
curl http://localhost
```

Expected: Welcome to Linux Exam. Use the active firewall zone if it differs from the default.

### Q2. Top CPU processes and termination

```bash
ps aux --sort=-%cpu | head -n 11
sleep 300 &
PID=$!
echo "$PID"
ps -p "$PID"
kill "$PID"
ps -p "$PID"
```

11 lines include the header and ten processes. The final ps should no longer show the sleep process (allow a moment for termination).

## Slip No. 09

### Q1. NFS server configuration

```bash
sudo dnf install -y nfs-utils firewalld
sudo mkdir -p /srv/nfs_share
sudo chmod 755 /srv/nfs_share
sudo vi /etc/exports
```

Add this line (replace subnet with your actual VM subnet):

```bash
/srv/nfs_share 192.168.1.0/24(rw,sync,root_squash)
```

Save with Esc, :wq, Enter. For client writes, assign the directory to the client's matching numeric UID/GID; example 1000:1000, verify on client using id first.

```bash
sudo chown 1000:1000 /srv/nfs_share
sudo systemctl enable --now nfs-server firewalld
sudo exportfs -rav
sudo exportfs -v
sudo firewall-cmd --permanent --add-service=nfs
sudo firewall-cmd --permanent --add-service=mountd
sudo firewall-cmd --permanent --add-service=rpc-bind
sudo firewall-cmd --reload
sudo firewall-cmd --list-all
```

The export should show rw and the chosen subnet. Keep root_squash enabled; use the matching non-root client account for writes.

### Q2. Default permission mask

```bash
umask 027
umask
touch mask_file.txt
mkdir mask_dir
ls -ld mask_file.txt mask_dir
```

For newly created objects, expected file mode is 640 (-rw-r-----) and directory mode is 750 (drwxr-x---). umask applies to the current shell.

## Slip No. 10

### Q1. Mount NFS share on client

```bash
sudo dnf install -y nfs-utils
SERVER=192.168.1.10
showmount -e "$SERVER"
sudo mkdir -p /mnt/nfs_client
sudo mount "$SERVER:/srv/nfs_share" /mnt/nfs_client
touch /mnt/nfs_client/testfile.txt
ls -l /mnt/nfs_client
df -h /mnt/nfs_client
```

Replace SERVER with the actual NFS server IP. Use a non-root user with matching server-side write permissions (see Slip 09). df shows the remote filesystem.

### Q2. Memory logging with while loop

```bash
nano memory_log.sh
```

Enter the script and save.

```bash
#!/bin/bash
count=1
while [ "$count" -le 5 ]; do
    date >> /tmp/memory.log
    free -h >> /tmp/memory.log
    count=$((count + 1))
    if [ "$count" -le 5 ]; then
        sleep 2
    fi
done
```

Execute and verify:

```bash
chmod +x memory_log.sh
./memory_log.sh
cat /tmp/memory.log
```

Five timestamped memory reports are appended, two seconds apart.

## Slip No. 11

### Q1. Automated home backup

```bash
nano backup.sh
```

Enter the following script and save.

```bash
#!/bin/bash
set -e
umask 077
DEST=/backup
DATE=$(date +%Y%m%d)
mkdir -p "$DEST"
tar -czf "$DEST/home_$DATE.tar.gz" -C / home
echo 'Backup completed successfully'
```

Execute and verify:

```bash
chmod +x backup.sh
sudo ./backup.sh
sudo ls -lh /backup/home_*.tar.gz
```

Expected: home_YYYYMMDD.tar.gz with the current date. Existing same-day backup is overwritten.

### Q2. Daily cron job at 9 AM

```bash
sudo dnf install -y cronie
sudo systemctl enable --now crond
sudo install -m 700 backup.sh /usr/local/sbin/lab-backup.sh
sudo crontab -e
```

Add this line to the root crontab, because the backup requires access to /home and /backup:

```bash
0 9 * * * /usr/local/sbin/lab-backup.sh
```

Save and verify:

```bash
sudo crontab -l
```

The entry schedules execution every day at 09:00 system time. For a normal user script use crontab -e and crontab -l without sudo.

## Slip No. 12

### Q1. Find configuration files

```bash
sudo find /etc -type f -name '*.conf' > /tmp/conf_list.txt
head -n 5 /tmp/conf_list.txt
tail -n 5 /tmp/conf_list.txt
```

The first and last five paths are displayed. Exact files depend on installed software.

### Q2. Install and run htop

```bash
dnf search htop
dnf info htop
sudo dnf install -y htop
htop
```

Press q or F10 to exit. If unavailable, an approved EPEL repository for your CentOS version may be required; enable it before repeating the commands.

## Slip No. 13

### Q1. Output and error redirection

```bash
ls /tmp > /tmp/combined.log
ls /nonexistent_lab_directory >> /tmp/combined.log 2>&1
ls /etc >> /tmp/combined.log 2>&1
cat /tmp/combined.log
```

> creates or overwrites; >> appends; 2>&1 sends standard error to the same destination as standard output. The file contains listings and the error.

### Q2. Temporary static route

```bash
ip route
GW=$(ip -4 route show default | awk 'NR==1 {print $3}')
echo "$GW"
```

Ensure GW is a valid reachable gateway before continuing.

```bash
sudo ip route add 192.168.50.0/24 via "$GW"
ip route show 192.168.50.0/24
ip route
```

The destination route appears via the gateway. It is temporary; remove after the exercise if needed:

```bash
sudo ip route del 192.168.50.0/24 via "$GW"
```

## Slip No. 14

### Q1. SFTP upload and download

```bash
sudo dnf install -y openssh-server openssh-clients
sudo systemctl enable --now sshd
systemctl status sshd --no-pager
mkdir -p /tmp/sftp_lab
cd /tmp/sftp_lab
echo 'SFTP test' > upload.txt
sftp "$(whoami)@localhost"
```

Accept the verified host key if prompted and authenticate. At the sftp> prompt run:

```bash
put upload.txt lab_uploaded.txt
get lab_uploaded.txt downloaded.txt
ls
exit
```

Back at the shell:

```bash
cat downloaded.txt
```

Expected: SFTP test. Remote home must be writable and authentication configured.

### Q2. Anacron configuration

```bash
sudo dnf install -y cronie-anacron
sudo cat /etc/anacrontab
sudo anacron -T
echo $?
```

Exit status 0 indicates valid syntax. The configuration contains period, delay, job identifier and command fields.

## Slip No. 15

### Q1. Users, group and directory ownership

```bash
sudo useradd -m alice
sudo useradd -m bob
sudo groupadd netsec
sudo usermod -aG netsec alice
sudo usermod -aG netsec bob
sudo mkdir -p /opt/project
sudo chown alice:netsec /opt/project
ls -ld /opt/project
```

The directory owner and group should be alice and netsec. Group membership is included as a useful setup step.

### Q2. Copy script with two arguments

```bash
nano file_copy.sh
```

Enter and save:

```bash
#!/bin/bash
if [ $# -ne 2 ]; then
    echo "Usage: $0 source destination"
    exit 1
fi
if [ -e "$1" ] || [ -L "$1" ]; then
    cp -a -- "$1" "$2" && echo 'Copy successful'
else
    echo 'Source does not exist'
    exit 1
fi
```

Execute and verify:

```bash
chmod +x file_copy.sh
echo 'Sample' > source.txt
./file_copy.sh source.txt /tmp/source_copy.txt
ls -l /tmp/source_copy.txt
./file_copy.sh
```

The copy preserves attributes; missing arguments display usage.

## Slip No. 16

### Q1. gzip and bzip2 compression

```bash
sudo dnf install -y gzip bzip2
echo 'Linux compression test' > sample.txt
gzip sample.txt
ls -l sample.txt.gz
gzip -t sample.txt.gz && echo 'gzip verified'
gunzip sample.txt.gz
cat sample.txt
bzip2 sample.txt
ls -l sample.txt.bz2
bzip2 -t sample.txt.bz2 && echo 'bzip2 verified'
bunzip2 sample.txt.bz2
cat sample.txt
```

Both compression tests should succeed and original text should be restored.

### Q2. Virtual memory and disk I/O

```bash
sudo dnf install -y sysstat procps-ng
vmstat -y 1 5
iostat -y -xz 1 5
```

Five interval reports are shown. -y omits the initial since-boot report; vmstat shows memory and CPU, iostat shows disk activity. If vmstat lacks -y, use vmstat 1 6 and disregard its first report.

## Slip No. 17

### Q1. vi and input redirection

```bash
vi five_lines.txt
```

Press i and type these five lines:

```bash
Linux Administration
File Management
Network Security
User Management
System Monitoring
```

Press Esc, type :wq and press Enter. Then run:

```bash
cat < five_lines.txt
```

All five lines appear. < supplies the file as standard input to cat.

### Q2. Cron uptime logging

```bash
sudo dnf install -y cronie
sudo systemctl enable --now crond
crontab -e
```

Add the following line, save and exit:

```bash
* * * * * /usr/bin/uptime >> /tmp/uptime.log
```

Verify the entry and wait at least one minute:

```bash
crontab -l
cat /tmp/uptime.log
```

The file contains uptime and load averages; a new line is appended each minute. Remove the test entry after the lab.

## Slip No. 18

### Q1. Schedule and cancel reboot

```bash
uptime
sudo shutdown -r +5
sudo shutdown -c
```

Run cancellation immediately, before five minutes elapse. Expected: a reboot scheduling message followed by cancellation; the VM remains running.

### Q2. Read-only ACL and removal

```bash
sudo dnf install -y acl
id labuser || sudo useradd -m labuser
echo 'Shared document' > /tmp/shared_doc.txt
chmod 600 /tmp/shared_doc.txt
setfacl -m u:labuser:r /tmp/shared_doc.txt
getfacl /tmp/shared_doc.txt
sudo -u labuser cat /tmp/shared_doc.txt
setfacl -x u:labuser /tmp/shared_doc.txt
getfacl /tmp/shared_doc.txt
```

The named ACL initially shows r--; after removal the named entry disappears. The user can read while the ACL is present.

## Slip No. 19

### Q1. Create ten files using for loop

```bash
nano create_files.sh
```

Enter and save:

```bash
#!/bin/bash
set -e
TARGET=${1:-/tmp/loop_files}
mkdir -p "$TARGET"
for i in {1..10}; do
    touch "$TARGET/file_$i.txt"
done
```

Execute and verify:

```bash
chmod +x create_files.sh
./create_files.sh /tmp/loop_files
ls -1 /tmp/loop_files
```

Ten files named file_1.txt through file_10.txt are created.

### Q2. Configure DHCP

```bash
ip -br addr
nmcli device status
nmcli connection show
```

Replace the example connection name with your actual profile. Use the VM console.

```bash
CON='Wired connection 1'
sudo nmcli con mod "$CON" ipv4.method auto \
  ipv4.addresses '' ipv4.gateway '' ipv4.dns '' \
  ipv4.ignore-auto-dns no connection.autoconnect yes
sudo nmcli con up "$CON"
ip -br addr
ip route
```

An IPv4 address and route should be assigned if DHCP is available on the VM network.

## Slip No. 20

### Q1. Apache and client verification

```bash
sudo dnf install -y httpd firewalld
echo 'Linux Lab Web Server' | sudo tee /var/www/html/index.html
sudo systemctl enable --now httpd firewalld
sudo firewall-cmd --permanent --add-service=http
sudo firewall-cmd --reload
sudo firewall-cmd --list-all
ip -br addr
curl http://localhost
```

On the client VM (replace the example IP with the server IP):

```bash
curl http://192.168.1.10
```

Expected: Linux Lab Web Server. Both VMs must have network connectivity; use the correct firewall zone.

### Q2. Installed kernel packages and system details

```bash
dnf list installed
dnf list installed | grep '^kernel'
uname -a
```

The filtered list shows installed kernel packages; uname -a reports the currently running kernel and architecture. Installed and running versions can differ.
