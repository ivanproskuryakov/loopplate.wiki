### Local dependency
```
npm install --global shipit-cli

```

### Remote deps.

binaries:
```
apt-get install build-essential
apt-get install python
apt-get install mongodb
apt-get install git
apt-get install unicode-data #optional, https://github.com/ivanproskuryakov/resport.today/issues/233#issue-187515298
```

node:
```
https://nodejs.org/en/download/package-manager/#debian-and-ubuntu-based-linux-distributions
sudo apt-get install -y nodejs
```

node -g:
```
npm install -g bower
npm install -g grunt-cli
npm install -g gulp
npm install -g strongloop
npm install -g pm2
npm install -g node-gyp
npm install -g node-sass
npm install -g graceful-fs
```

Created needed directories:
```
mkdir -p /var/www
mkdir -p /data/db/

### Known problems
pm2 was not launched:
```sh
> cd /var/www/current && pm2 delete all && pm2 start pm2.json 
```

gulp is not launching because of node-sass:
```sh
> rm -rf /var/www/current/node_modules/node-sass/
```


JAVA: 
```
// jre install
sudo add-apt-repository ppa:webupd8team/java
sudo apt-get update
sudo apt-get install oracle-java8-installer

// SET JAVA_HOME

// Copy the installation path
sudo update-alternatives --config java

sudo nano /etc/environment
// add this line with {PATH} replaced with path from previous cmd
JAVA_HOME="{PATH}"

// reload
source /etc/environment

// test 
echo $JAVA_HOME
```

### Swap, The Faster Way
https://www.digitalocean.com/community/tutorials/how-to-add-swap-on-ubuntu-14-04
