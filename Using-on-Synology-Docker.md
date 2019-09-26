# Prepare Synology & Docker
## Install docker from package manager
I assume you know how to do this, if you don't head home now!

## Prepare mapped volumes
1. In filestation create a new shared folder with the following parameters:
  * name = hdsentinel
  * hide shared folder in 'my network places' = checked
  * enable recycle bin = unchecked
2. Click Next
  * Encrypt folder = unchecked
3. Click next
4. Click next on the 'advanced setting' page (don't change anything)
5. click apply on 'confirm settings' page

You will now be shown the permissions table for this folder.

You need to make sure it is accessible by the windows user on the windows machine where you run HDSentinel
It is beyond the scope of this how-to for detail on how to do that, i assume you already have shared folders in your environment

## Download scyto/hdsentinel:latest Image
1. Start the docker app
2. select registry
3. use search box to find the following
  * scyto/hdsentinel
4. highlight the image and click download

## Create hdsentinel container
1. In image select scyto/sentinel:latest and click launch
2. leave general settings alone - container name should be sentinel1
3. check 'execute container at high privilege
4. Click advanced settings
5. on volume tab add the following:
  * hdsentinel folder to mount path /etc/sentinel leave as read/write5.
6. there are no more settings to modify so click apply
7. Click NEXT click APPLY

Now run the container and wait for 10 to 15 mins to check the report is created in the hdsentinel folder (remember you need to click refresh in Filestation to see new files).

You are now ready to setup the NAS featured of HDSentinel as per their instructions.