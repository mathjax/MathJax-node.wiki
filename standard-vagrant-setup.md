Long term: a reliable vagrant setup will be helpful to track down bugs.

## Notes for `config.vm.box = "ubuntu/trusty64"`

On ubuntu 14.04, vagrant 1.5.4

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

## some rough notes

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


6. Install `n` to manage node versions https://github.com/visionmedia/n (most people suggest adding the ppa ppa:chris-lea/node.js but for some reason this gives me screwed up packages today)

        $ sudo npm install -g n

7. Install current node 0.10.28 

        $sudo n 0.10.28

8. Note:  now `node -v` gives `0.10.28` but `nodejs -v` is still at `0.10.25`

    **dpvc:** At this point I did

        $ sudo apt-get remove gyp

    This removes the older npm and nodejs as well, so you are left with only the
    one in `/usr/local/bin` rather than the original one in `/usr/bin` from the
    `sudo apt-get install npm`.

9. Update npm

        $ sudo npm update -g

7. (npm should have updated)

    **dpvc:** nothing happened for me.

9. Install git

        $ sudo apt-get install git

9. Get MathJax-node working

        $ npm install https://github.com/mathjax/MathJax-node/tarball/master

    I had to remove the `tmp` directory first since it was created under `sudo`.

    After that, I removed the `tmp` directory created by `npm`, and moved the `MathJax-node`
    directory out of the `node_modules` directory and deleted the empty `node_modules`.

        $ rmdir tmp
        $ mv node_modules/MathJax_node .
        $ rmdir node_modules

10. Install MathJax 2.4-node, Batik etc.

        $ cd MathJax-node
        $ git clone https://github.com/dpvc/MathJax mathjax
        $ cd mathjax
        $ git checkout nodejs
        $ cd ..


## to minify random edits: @pkra's notes

Setting up MathJax-node on an Ubuntu 14.04LTS box.

1. Get Vagrant http://www.vagrantup.com/downloads.html

1. Create and change to a project folder

    `mdkir /tmp/vagrant && cd /tmp/vagrant`

2. Initialize vagrant with an Ubuntu 14.04 VM

        $ vagrant init ubuntu/trusty64

3. Optional: For future proofing the machine against virtualbox updates, install the plugin.

        $ vagrant plugin install vagrant-vbguest

4. Start VM and login

        $ vagrant up
        $ vagrant ssh

5. Install git and npm -- this will install nodejs 0.10.25 from the ubuntu repository

        $ sudo apt-get install npm git

6. Install [visionmedia's n](https://github.com/visionmedia/n) to manage node versions (I wouldn't mind using `ppa:chris-lea/node.js` but this somehow breaks npm for me; might be the VM)

        $ sudo npm install -g n

7. Install current node stable (at time of writing `0.10.29`)

        $ sudo n stable

8. Remove gyp and clean up

        $ sudo apt-get remove gyp && sudo apt-get autoremove

    This removes the older npm and nodejs as well, so you are left with only the
    one in `/usr/local/bin` rather than the original one in `/usr/bin` from the
    `sudo apt-get install npm`.

9. Update npm (at time of writing: to `1.4.15`)

        $ sudo npm update -g

10. For some reason, I needed to repeat this three times to see some results (a connection issue?)

11. Switch to shared `/vagrant`

        $ cd /vagrant

12. Note: npm uses symlinks which do not work in the shared folder -- always use `--no-bin-links` option!

13. Clone MathJax-node and change to it.

        $ git clone https://github.com/mathjax/MathJax-node/ && cd MathJax-node

14. Install dependencies

        $ npm install --no-bin-links

15. I had lots of connection trouble here. When in doubt use `sudo npm cache clean && npm cache clean`

16. Quick install MathJax branch for nodejs support

        $ wget --no-check-certificate https://github.com/dpvc/MathJax/archive/nodejs.tar.gz
        $ tar -C . -xvf nodejs.tar.gz MathJax-nodejs/unpacked
        $ mv MathJax-nodejs mathjax

17. Run some tests

        $ ./bin/tex2mml "\qquad 1"

