Welcome to the steam-team wiki!

### Team Resources

#### Dradis
* [Dradis Server](http://ec2-54-190-49-0.us-west-2.compute.amazonaws.com)

##### Docker Install
Setup using the following commands to create a Dradis instance on an EC2 using [this image](https://hub.docker.com/r/ikuturso/dradis/)
```
$ mkdir dbdata
$ sudo docker run -d -p80:3000 -v"$(pwd)/dbdata:/dbdata" --name dradis-steam ikuturso/dradis:latest
```

#### OpenVAS
* [OpenVAS Server](https://ec2-54-190-49-0.us-west-2.compute.amazonaws.com)

##### Docker Install
Setup used the following command to create a OpenVAS Docker instance on an EC2 using [this image](https://hub.docker.com/r/mikesplain/openvas/):
```
$ mkdir openvas-data
$ sudo docker run -d -p "443:443" -p "9390:9390" -e PUBLIC_HOSTNAME=ec2-54-190-49-0.us-west-2.compute.amazonaws.com -e OV_PASSWORD=xxx -v $(pwd)/openvas-data:/var/lib/openvas/mgr/ --name openvas-steam mikesplain/openvas:9
```

After install, log into the Docker container and run the following commands:
```
$ greenbone-nvt-sync
$ openvasmd --rebuild --progress
$ greenbone-certdata-sync
$ greenbone-scapdata-sync
$ openvasmd --update --verbose --progress
$ /etc/init.d/openvas-manager restart
$ /etc/init.d/openvas-scanner restart
```
