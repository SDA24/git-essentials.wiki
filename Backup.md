First, specify the storage path of the backup files. **By default**, **backup files are stored in /var/opt/gitlab/backups**. If you want to choose a **different path**, you need to **change** this setting in the **gitlab.rb** file.

`editor /etc/gitlab/gitlab.rb`

Set the value of **gitlab_rails['backup_path']**. For example:

`gitlab_rails['backup_path'] = '/your/custom/backup/path'`

**Save** the settings and **exit** the editor.

Reconfigure:

`gitlab-ctl reconfigure`

**Inside** the **container**, run the following **command** to create a **backup**:

`gitlab-backup create`

This command will create a .tar file in the backup path you set. The file name will include the date and time it was created.

**Note:**
**Move the backup to a safe place:**

For added security, it's best to move the backup file to a secure location **outside of the GitLab server**. You can do this using scp or other tools.

**Restore from backup file (if needed):**

`ls /your/custom/backup/path`

Run the following command to **restore** the data from the backup file (**replace** with the **date and time** of your backup file):

`gitlab-backup restore BACKUP=<timestamp>`

`gitlab-ctl reconfigure`


