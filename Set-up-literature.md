
## TODOs

- [ ] Update Vagrantfile to enable sync of codebase folders using nfs


## Setup box

0. Ensure:
 - Vagrant
 - Virtualbox

1. `mkdir box`
2. `cd box` and put the `Vagrantfile` from [here](https://gist.github.com/jitendra-1217/5e9ee2af5e962f9400a24804dffa5530) in this directory
3. `vagrant up`
4. `vagrant ssh`

## Inside the box

### Clone repo & install dependencies

1. [Setup](https://help.github.com/articles/generating-an-ssh-key/) your ssh keys
2. `git clone git@github.com:Raghav-Sao/literature.git`
3. `cd literature`
4. `php composer.phar install`

### Setup server

1. Copy the contents of the nginx file from [here](https://gist.github.com/jitendra-1217/5e9ee2af5e962f9400a24804dffa5530) to `/etc/nginx/sites-available/literatre`
2. `sudo ln -s /etc/nginx/sites-available/literature /etc/nginx/sites-enabled/`
3. `sudo service nginx reload`

4. Add in /etc/hosts at the end: `127.0.0.1 www.literature.dev`


## Outside the box (In host machine)

1. Add in /etc/hosts at the end: `192.168.33.10  www.literature.dev`
2. You're all ready, browse to `www.literature.dev` 👍 
