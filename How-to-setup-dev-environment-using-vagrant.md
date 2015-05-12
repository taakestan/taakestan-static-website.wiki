1. Install [vagrant](http://docs.vagrantup.com/v2/installation/)
1. Clone the repo: `git clone https://github.com/taakestan/taakestan-static-website.git`
1. `cd taakestan-static-website`
1. Startup vagrant: `vagrant up` (On first execution, this would download about 500MB of data and can take a while depending on your internet connection speed)
1. SSH into the vagrant VM: `vagrant ssh`
1. You should now be able to run Awestruct: `awestruct` 
1. You can see the project files synced under /vagrant directory: `cd /vagrant && ls`
1. You can edit the files using your favourite editor in your host OS and only run the awestruct/rake commands from the linux VM shell
1. You can run a server on vagrant to preview the generated website: `cd /vagrant && rake clean preview`
1. Try in your browser http://localhost:4242 (port 4242 is forwarded from host to vagrant)
1. When finished with development, you can hibernate the VM using: `vagrant suspend`
1. Or shutdown by: `vagrant halt`
1. To start it again, just use: `vagrant up`