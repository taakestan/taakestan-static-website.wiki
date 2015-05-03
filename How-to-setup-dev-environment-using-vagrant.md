1. Install [vagrant](http://docs.vagrantup.com/v2/installation/)
1. Clone the repo: `git clone https://github.com/taakestan/taakestan-static-website.git`
1. `cd taakestan-static-website`
1. Startup vagrant: `vagrant up` (This would download more than 1GB of data and can take a while depending on your internet connection speed)
1. SSH into the vagrant vm: `vagrant ssh`
1. Try running Awestruct: `awestruct` 
1. You can see the project files synced under /vagrant directory: `cd /vagrant && ls`
1. You can edit the files using your favourite editor in your host OS and only run the awestruct commands from the linux vm