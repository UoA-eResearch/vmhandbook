---
title:  "Connect to a Research Drive on a Linux computer"
categories: linux admin howto drive
---

1. If you are **off-campus** connect via the University [Virtual Private Network](https://www.auckland.ac.nz/en/students/academic-information/postgraduate-students/postgraduate/postgraduate-support-and-services/vpn-service.html) (VPN).

2. Install `cifs-utils` and create a `mount` directory. This requires sudo privileges.

   On Ubuntu:

   ```bash
   sudo apt-get update
   sudo apt-get install cifs-utils
   ```

   On Red Hat:

   ```bash
   sudo yum update
   sudo yum install cifs-utils
   ```

3. Mount a drive using the below script.

   <p class="personalised-default">Adjust the name of your drive in the variable <code class="language-plaintext highlighter-rouge">drive_name</code> at the beginning of the script to your needs.</p>
   <p class="personalised-default">Note: For drives created after mid-September 2026, the drive location starts with <code class="language-plaintext highlighter-rouge">//research.drive.auckland.ac.nz/</code>, whereas for drives created before mid-September 2026 it starts with <code class="language-plaintext highlighter-rouge">//files.auckland.ac.nz/research/</code>.</p>
   <p class="personalised-message" style="display:none;">This script has been personalised for your drive, <code class="language-plaintext highlighter-rouge personalised-drive-name"></code>.</p>

   ```bash
   #!/bin/bash

   drive_name="rescer201800002-cer-researchfolder-test"
   share="//research.drive.auckland.ac.nz/${drive_name}"

   smb_version="3.0"

   mountpoint="${HOME}/${drive_name}"
   common_options="iocharset=utf8,workgroup=uoa,uid=${USER},dir_mode=0700,file_mode=0700,nodev,nosuid,vers=${smb_version}"
   options="username=${USER},${common_options}"

   mkdir -p ${mountpoint}
   sudo mount -t cifs "${share}" "${mountpoint}" -o "${options}"
   if [ "$?" -gt "0" ]; then
      rmdir ${mountpoint}
   fi
   ```
   {: .personalised-code}

   If you save this code in the file `~/mount_drive.sh` and give it executable permissions via `chmod u+x ~/mount_drive.sh`, you can then run the script like this:
   
   ```bash
   ~/mount_drive.sh
   ```

4. If you need to unmount the drive:

   ```bash
   sudo umount -l ${HOME}/rescer201800002-cer-researchfolder-test
   ```
   {: .personalised-code}

   <p class="personalised-default">Make sure you adjust the target of this command, <code class="language-plaintext highlighter-rouge">${HOME}/rescer201800002-cer-researchfolder-test</code> in this example, to the location you used when you mounted your research drive.</p>

See [Advanced drive mounting in Linux environments]({{ site.baseurl }}{% link _doc/mount-advanced.md %}) for more information.

<script src='{{"/assets/doc/personalised-instructions.js" | relative_url}}'></script>
<script>initPersonalisedInstructions("linux", { exampleName: "rescer201800002-cer-researchfolder-test", exampleBasePath: "//research.drive.auckland.ac.nz/" })</script>
