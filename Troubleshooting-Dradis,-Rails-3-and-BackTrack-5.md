**This will get your environment running but the application may not work correctly. This is a means to help contribute to the Rails 3 version, branch 2.8 of Dradis**

Install NodeJS on BackTrack 5

    $ cd ~/
    $ git clone https://github.com/joyent/node.git
    $ cd ~/node
    $ git checkout v0.6.3
    $ ./configure
    $ make
    $ sudo make install
    $ node -v (if it gives you a version, we are ready to proceed to the next steps)

Remove the old version of Dradis

    $ rm -rf /pentest/misc/dradis

Download the newest version of Dradis

    $ cd /pentest/misc
    $ git clone git://github.com/dradis/dradisframework.git
    $ cd dradisframework/

Next, get your deps installed

    $ bundle install

Download the reset script, change it to executable, and execute it (do this from the dradisframework folder)
 
    $ cd /pentest/misc/dradisframework
    $ wget https://raw.github.com/dradis/meta/master/reset.sh
    $ chmod +x reset.sh
    $ ./reset.sh

NOTE: You will get a warning here but it won't affect starting up the console. Essentially, add_to_base is a deprecated method which is invoked because we have an error where images/css don't appear in the public folder.

That should be it, now download the start script and run it (from dradisframework folder)
   
    $ cd /pentest/misc/dradisframework
    $ wget https://raw.github.com/dradis/meta/master/start.sh
    $ chmod +x start.sh
    $ ./start.sh

Note: If you'd like to make dradis accessible to other people on the network, from the dradisframework folder

    $ RAILS_ENV=production ruby script/rails server -b 0.0.0.0 -p 443

The `-b` option binds this to an externally accessible interface and the `-p` option can be changed if you'd like to use a port other than 443.
    
