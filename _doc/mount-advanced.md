---
title:  "Advanced drive mounting in Linux environments"
categories: howto linux admin
---

# Contents <!-- omit in toc -->
- [Persistent Research Drive Mount](#persistent-research-drive-mount)
- [Shared Research Drive Access](#shared-research-drive-access)
- [Symbolic links within a Research Drive](#symbolic-links-within-a-research-drive)

## Persistent Research Drive Mount

System maintenance on the vm will cause it to occasionally reboot.
This section outlines how to ensure the drive is automatically remounted after reboot.

### Set up a credentials file <!-- omit in toc -->

Create a file in your home-directory of the vm named (e.g.) `.cifs_credentials`,
and edit it to contain the lines

```
username=<your_UOA_username>
password=<your_UOA_password>
domain=UOA
```

Now protect that file by changing its permissions to give you, and no-one else,  read-only access:
```bash
chmod 0600 ~/.cifs_credentials
```

### Gather auxilliary information <!-- omit in toc -->

Find your user identity on the vm with the command

```bash
id
```

and observe the values of your *uid* and *gid* (user-id and group-id).

We assume you mount the drive on your home directory as above, e.g. `~/<research_drive_mount_point>`.

### Edit /etc/fstab with sudo <!-- omit in toc -->

Using sudo, edit the file `/etc/fstab` and append the following line to it, substituting your values:

Use `<drive_server_path_prefix>` as either `//research.drive.auckland.ac.nz/` (drives created after mid-September 2026) or `//files.auckland.ac.nz/research/` (drives created before mid-September 2026).

```
<drive_server_path_prefix><research_drive_name>  /home/<your_username_on_the_vm>/<research_drive_mount_point>  cifs nofail,credentials=/home/<your_username_on_the_vm>/.cifs_credentials,uid=<your_uid>,gid=<your_gid>,users 0   0
```

Unmount the Research Drive in order to test the fstab configuration:

```bash
sudo mount -av
```
----

## Shared Research Drive Access
(Taken from [RedHat documentation](https://access.redhat.com/documentation/en-us/red_hat_enterprise_linux/8/html-single/managing_file_systems/index#proc_accessing-a-share-as-a-user_assembly_performing-a-multi-user-smb-mount))

One method of sharing a mount of a Research Drive is by having an admin user set up the mount with the multiuser option, mounting the drive, and then letting individual users authenticate with cifs using their credentials.

### Superuser setup <!-- omit in toc -->

1. A superuser creates the folder `/mnt/<research_drive_name>`
   with group owner the vm's rw(user) group name:

   ```bash
   mkdir -p /mnt/<research_drive_name>
   chown <user>:<vm_rw_group_name> /mnt/<research_drive_name>
   ```

2. This superuser then creates a secure credentials file for their access to the Research Drive:

   E.g. create the file `/<some_directory_path>/.smb.cred`
   to contain the details:

   ```code
   user=<UOA_username>
   password=<UOA_password>
   domain=UOA
   ```

   ```bash
   chmod 0600 /<some_directory_path>/.smb.cred
   ```

3. With sudo permissions, edit the file `/etc/fstab` instructing that the Research Drive be mounted with these credentials, with the multiuser attribute:

   Note: For drives created after mid-September 2026, the drive location starts with `//research.drive.auckland.ac.nz/`, whereas for drives created before mid-September 2026 it starts with `//files.auckland.ac.nz/research/`.

   ```bash
   <drive_server_path_prefix><research_drive_name>  /mnt/unifiles   cifs multiuser,sec=ntlmssp,credentials=/<some_directory_path>/.smb.cred,noauto  0 0
   systemctl daemon-reload
   ```

4. A superuser effectively mounts the drive under their username, supplying the credentials file to /etc/fstab.

### User access <!-- omit in toc -->

Any user of the vm who has access to the research-drive (belongs to the appropriate vmuser group) then
provides their credentials for the research-drive server (`research.drive.auckland.ac.nz`) to the kernel’s keyring with the command:

```bash
cifscreds add -u $USER research.drive.auckland.ac.nz
```

They can then access the drive with their permissions in the directory `/mnt/<research_drive_name>`.

## Symbolic links within a Research Drive
--

If you want to create symbolic links within a Research Drive, add the option `mfsymlinks` to the list you provide in your original mount command:

```bash
options="username=${USER},${common_options},mfsymlinks"
```