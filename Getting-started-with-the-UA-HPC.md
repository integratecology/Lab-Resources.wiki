Tutorial video: https://www.youtube.com/watch?v=xlgL6u1jkVI

Registering for an HPC account:
- go to the UA HPC portal at https://portal.hpc.arizona.edu/portal/ (this will automatically register you)
- then go to https://portal.hpc.arizona.edu/portal/sendlink.php and enter jmalston@arizona.edu in the email address bar
- JMA will then sponsor your request

Adding users or XDISK storage (for PIs):
- go to the UA HPC portal at https://portal.hpc.arizona.edu/portal/
- click on “Manage Groups”, “Add New Group”, and then you can name the group and add members to the group (i.e., add grad students) —> you can also do this if you want to add a group for a class to be able to access the HPC
- click on “Storage”, then “Manage XDISK” —> enter the size of storage allocation that you’d like (up to 20TB is free) and the duration (up to 300 days, which then can be renewed for another 300 days when your allocation is up)

Storage information:
For storage, each user gets a standard allocation of 50GB in their home directory (i.e., /home/jmalston/), and then each PI gets 500GB in their shared group directory (i.e., /groups/jmalston/), so the xdisk is only if you need more space than that. Each compute node has 1.4TB of space in its /tmp directory, which they recommend using for analyses that generate a bunch of temporary files (but this space gets wiped when the job finishes).

Logging in:
ssh netid@hpc.arizona.edu
then type “shell” to access the login nodes. To request an interactive session, you use salloc like on other slurm-based HPCs. One important thing to note is that each PI gets 100,000 CPU hours/month on the main cluster for “standard” allocation (not-pre-emptable; --partition=standard) and then unlimited “windfall” allocation (which is pre-emptable; --partition=windfall).