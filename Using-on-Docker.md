It is beyond the scope of how to install docker on your Linux platform.

Generally if you are on a debian or ubuntu system the command `$ sudo apt update \ && apt-get install docker-ce docker-ce-cli containerd.io` is enough to get you started.

If you need more details or have a complex setup please see [Office Debian Docker Instructions](https://docs.docker.com/install/linux/docker-ce/debian/) or one of the many tutorials easily found on the interwebs.

Once you have docker installed you will need:
1.  create a directory to store the report in, eg:
`$ sudo mkdir /etc/hdsentinel`
2. create you docker container with the following command line:
`$ sudo docker run --privileged -v /:/etc/hdsentinel:rw  scyto/sentinel`

Your container should now be running, wait 10 to 15 mins for the first report to show up in the /etc/hdsentinel directory.  You can open these in your web browser on your host to see the reports.

**Remember you will need to share this directory so it is accessible by a windows machine and user if you want to use the windows desktop app to monitor the linux machine.**
