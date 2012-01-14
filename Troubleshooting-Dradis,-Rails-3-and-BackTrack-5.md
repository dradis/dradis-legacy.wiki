# IN PROGRESS, THIS PAGE IS NOT FULLY READY TO VIEW/USE

Remove the old version of Dradis

    $ rm -rf /pentest/misc/dradis

Download the newest version of Dradis

    $ cd /pentest/misc
    $ git clone git://github.com/dradis/dradisframework.git

Install NodeJS on BackTrack 5

    $ cd ~/
    $ git clone https://github.com/joyent/node.git
    $ cd ~/node
    $ git checkout v0.6.3
    $ ./configure
    $ make
    $ sudo make install
    $ node -v (if it gives you a version, we are ready to proceed to the next steps)