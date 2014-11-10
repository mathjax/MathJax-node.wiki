Long term: a reliable vagrant setup will be helpful to track down bugs.

## quick notes for `ubuntu/trusty64`

Host: ubuntu 14.04, vagrant 1.5.4

3. setting up vagrant

Nothing fancy.

    $ vagrant init ubuntu/trusty64 && vagrant up && vagrant ssh

2. in the the VM

A couple of dependencies.

    $ sudo add-apt-repository ppa:chris-lea/node.js 
    $ sudo apt-get update
    $ sudo apt-get install nodejs git build-essential
    $ npm install https://github.com/mathjax/MathJax-node/tarball/master

Build essentials are required for node-gyp shenanigans (contextify has trouble rebuilding node-gyp). This might go away in the future.

## longer notes

Setting up nodejs on an Ubuntu 14.04LTS box.

1. Get Vagrant http://www.vagrantup.com/downloads.html

1. Create and change to a project folder

2. Initialize vagrant

        $ vagrant init ubuntu/trusty64

3. Optional: For future proofing the machine against virtualbox updates, install the plugin.

        $ vagrant plugin install vagrant-vbguest

4. Start VM and login

        $ vagrant up
        $ vagrant ssh

5. Install npm -- this will install nodejs 0.10.25 from the ubuntu repository (note that ubuntu has some other application in their repository called "node" so it uses `nodejs`)

        $ sudo apt-get update && sudo apt-get upgrade
        $ sudo apt-get install npm


8.

If you run into node-gyp problems, try

        $ sudo apt-get remove gyp

(Ubuntu's gyp package and node-gyp can clash.)

9. Install git and build-essential

        $ sudo apt-get install git build-essential

9. Install MathJax-node

        $ npm install https://github.com/mathjax/MathJax-node/tarball/master
