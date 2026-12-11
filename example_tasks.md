# RHCSA Practice Exam Questions and Solutions:

OVERVIEW: Two machines (node1 and node2) were provided. Certain tasks had to be completed on node1 and the rest on node2.

### NODE 1

Tasks on this VM could be completed sequentially without worry that you'd set something up that would result in needing to wipe/rebuild the VM through the test console.

1. **Configure NTP to a specific URL.**
   - **Solution**: Use `chronyc sources` or `timedatectl set-ntp true` and then configure `/etc/chrony.conf` with the specific NTP URL.

2. **Use autofs for automatic mounting**:
   - **Solution**: Configure `/etc/auto.master` and `/etc/auto.misc`, followed by restarting the `autofs` service.

3. **Change the IP address/gateway/DNS of the main interface (eth0)**:
   - **Solution**: Used `nmtui` to modify the network settings.

4. **Change hostname to something specific**:
   - **Solution**: Use `hostnamectl set-hostname [new-hostname]`.

5. **Create a directory with specific permissions**:
   - **Task**: Ensure only group members could read, write, and execute, and all files/dirs inherit the group.
   - **Solution**: Use `mkdir` to create the directory, then set group permissions using `chmod 2770 [directory]`, and ensure the `set-GID` bit is set.

6. **Create a gzipped tar file of a certain directory**:
   - **Solution**: Use `tar -czvf /destination/directory.tar.gz /source/directory`.

7. **Schedule a cron job for a specific user**:
   - **Task**: Execute `/usr/bin/somefile` at a specific time.
   - **Solution**: Use `crontab -e -u [user]` and configure the correct time schedule. The cron format used depends on the given time.

8. **Copy all files owned by user frank to `/root/findresults`**:
   - **Solution**: Use `mkdir /root/findresults` if it didn’t exist, then use `find / -user frank -exec cp {} /root/findresults/ \;`.

9. **Search for matches in a long file and write them to another file**:
   - **Solution**: Use `grep 'string' /path/to/file > /path/to/outputfile`.

10. **Set default system target**:
    - **Solution**: Use `systemctl set-default graphical.target` to set the system to boot into the graphical mode by default.

11. **Pull an image from a given repository and create a container**:
    - **Task**: Set up volume mounts and persist the container as a service.
    - **Solution**: Use `podman pull [image]`, then `podman run --name [container_name] -v /host/folder:/container/folder [image]`. To persist it as a service, create a systemd service file for the container.

12. **SELinux issue with a web server on port 82**:
    - **Task**: Fix SELinux to allow web server access to port 82.
    - **Solution**: Use `semanage port -a -t http_port_t -p tcp 82` to add port 82 as a valid HTTP port.

13. **Create users with specific shells and passwords**:
    - **Solution**: Use `useradd` with `-s /sbin/nologin` for restricted users, then `passwd [username]` to set passwords.

14. **Set specific file permissions for user daffy**:
    - **Task**: Files should have `rw-rw-r--` and directories `rwxr-xr-x`.
    - **Solution**: Modify the `umask` value in `/etc/bashrc` to ensure new files and directories have these permissions.

15. **Mount an NFS directory**:
    - **Solution**: First, mount it with `mount -t nfs [nfs_server]:/nfs/server18 /mnt`, then add the entry to `/etc/fstab` for persistent mounting.

### NODE 2

The "dangerous" tasks were on this machine- and by dangerous I mean the sort of tasks that if you screwed them up then wiping the VM and restarting from scratch would be the fastest solution.

16. **Node2 was inaccessible**:
    - **Task**: Reset the root password.
    - **Solution**: Boot into single-user mode to reset the password.

17. **Extend a logical volume**:
    - **Solution**: Use `lvextend -L +[size] /dev/vgname/lvname` followed by `xfs_growfs /mountpoint` to resize the filesystem.

18. **Create PV, VG, and LV, and mount persistently**:
    - **Solution**: Use `pvcreate /dev/[device]`, `vgcreate [vgname] /dev/[device]`, `lvcreate -L [size] -n [lvname] [vgname]`, then format with `mkfs.xfs` and add to `/etc/fstab`.

19. **Add two repository URLs to `/etc/yum.repos.d/`**:
    - **Solution**: Create new `.repo` files in `/etc/yum.repos.d/` with the provided URLs.

20. **Create a partition, turn it into swap, and mount persistently**:
    - **Solution**: Use `fdisk` to create the partition, `mkswap /dev/[partition]`, `swapon /dev/[partition]`, then add the entry to `/etc/fstab`.

21. **Identify LVs, VGs, and PVs**:
    - **Solution**: Use `pvs`, `vgs`, and `lvs` commands to gather information about existing volumes.

22. **Use `tuned-adm` to set a system profile**:
    - **Solution**: Use `tuned-adm profile balanced` to set the default profile.
