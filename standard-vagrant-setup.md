Long term: a reliable vagrant setup will be helpful to track down bugs.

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
        $ git clone https://github.com/mathjax/MathJax mathjax
        $ cd mathjax
        $ git checkout nodejs
        $ cd ..