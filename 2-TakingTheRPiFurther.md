## Taking The Raspberry Pi Further

Programming on the Raspberry Pi is one of my favorite activities, but I
understand that not everyone is as passionate about code as I am.  There are
many different directions you can take with the Raspberry Pi that have nothing
to do with code.  This section is full of projects, solutions, and resources to
use the Raspberry Pi in creative ways.




## Projects

### Raspberry Pirate Radio

Have you ever wanted to run your own radio station?  You can turn your Raspberry
Pi into an FM radio transmitter using one wire and a Python script.

Notice: If the project was left running in the United States, the FCC could
track you down for using improper signals.  The problem is that depending on the
frequency you use, you could be interfering with frequencies used by emergency
services.  The reason for this is the makeshift antenna and program sends out
block shaped radio waves instead of sine waves.  This spills over to other
frequencies unintended by the program.

http://www.instructables.com/id/Raspberry-Pirate-Radio/

http://makezine.com/projects/raspberry-pirate-radio/

http://lifehacker.com/start-a-pirate-radio-station-with-a-raspberry-pi-and-a-1538837219

http://myhowtosandprojects.blogspot.com/2014/04/raspberry-pi-make-your-own-pirate-radio.html

### Build a robot

If you can power a light with GPIO pins, you can just as easily connect it to a
motor.  Add more motors and you have a robot.

http://diyhacking.com/raspberry-pi-robot/

[Book - Make a Raspberry Pi-Controlled Robot: Building a Rover with Python, Linux, Motors, and Sensors By Wolfram Donat](http://shop.oreilly.com/product/0636920031994.do)

### Create your own web server

What better way to learn web design than creating your own web server?  You can
turn a Raspberry Pi into an entire web stack.  ''LAMP'' stacks are very popular
among the industry (GNU/Linux + Apache + MySQL + PHP).  I prefer using smaller
programs to accomplish nearly the same thing.  I use GNU/Linux + Nginx + SQLite
+ PHP (LNSP) when using a web stack on the Raspberry Pi.  These can also
interact with Python.

https://wiki.archlinux.org/index.php/Nginx


### Create your own Baby Monitor

Most of the "smart" baby monitors on the market are always on devices connected
to the Internet that you do not control.  I built my own with
[PiCam](https://github.com/iizukanao/picam).  It can record to a file or stream
on your local area network (LAN).

```
# If you have not enabled camera, enable it with raspi-config then reboot
sudo raspi-config

# Install dependencies
sudo apt-get update
sudo apt-get install -y libharfbuzz0b
sudo apt-get install -y libfontconfig1

# Create directories and symbolic links
cat > make_dirs.sh <<'EOF'
DEST_DIR=~/picam
SHM_DIR=/run/shm
mkdir -p $SHM_DIR/rec
mkdir -p $SHM_DIR/hooks
mkdir -p $SHM_DIR/state
mkdir -p $DEST_DIR/archive
ln -sfn $DEST_DIR/archive $SHM_DIR/rec/archive
ln -sfn $SHM_DIR/rec $DEST_DIR/rec
ln -sfn $SHM_DIR/hooks $DEST_DIR/hooks
ln -sfn $SHM_DIR/state $DEST_DIR/state
EOF
chmod +x make_dirs.sh
./make_dirs.sh

# Optionally, increase microphone volume with alsamixer
#alsamixer

# Install picam binary
wget https://github.com/iizukanao/picam/releases/download/v1.4.6/picam-1.4.6-binary.tar.xz
tar xvf picam-1.4.6-binary.tar.xz
cp picam-1.4.6-binary/picam ~/picam/

# Run picam
#cd ~/picam
#./picam --alsadev hw:1,0

# Install nginx
sudo apt-get install -y nginx

# Edit nginx configuration
echo "Within the server { ... } block add these lines:"
echo "	location /hls/ {"
echo "		root /run/shm;"
echo "	}"

#	location /hls/ {
#		root /run/shm;
#	}
sudo nano /etc/nginx/sites-available/default

# Set Picam to start automatically
echo "Before exit 0, add this line:
echo "/home/pi/picam-1.4.6-binary/picam -o /run/shm/hls --alsadev hw:1,0"

# /home/pi/picam-1.4.6-binary/picam -o /run/shm/hls --alsadev hw:1,0

sudo nano /etc/rc.local

echo "Find your local IP address."
ip a

sudo reboot
```

On another machine, test your stream.

VLC can open video streams.  Kodi can open streams with the surveillance camera
add-on.

My address was:
http://192.168.1.208/hls/index.m3u8

https://github.com/iizukanao/picam


### Universal Translator

This project allows you to convert speech from one spoken language to another.
Record audio of talking, convert the audio to text, translate the text to
another language, and have it read back to you in another language.

http://www.daveconroy.com/turn-raspberry-pi-translator-speech-recognition-playback-60-languages/

https://github.com/dconroy/PiTranslate


### Connect Raspberry Pis to automate your home

The ''Internet of Things'' (IoT) is a way to connect everything together through
the Internet.  Purchasing IoT devices and appliances can be COSTLY unless you do
it yourself.  A single board computer and a little bit of Python knowledge can
start you on the path to creating your own IoT devices.  Slap a Raspberry Pi
onto a garage door, program it to listen for your phone to connect to the
network, and you have an automated garage door.  There are unlimited
possibilities now with single board computers.

http://www.informationweek.com/software/enterprise-applications/10-raspberry-pi-projects-for-learning-iot/d/d-id/1320757

https://www.raspberrypi.org/blog/tag/internet-of-things/

### Build your own camera

The Raspberry Pi foundation has designed two camera modules that can be easily
connected to the Raspberry Pi.  They are the camera and the infrared modules.

[RPi Camera Module](https://www.raspberrypi.org/products/camera-module/)

[RPi Infrared Camera Module](https://www.raspberrypi.org/products/pi-noir-camera/)

[RPi Camera help](https://www.raspberrypi.org/help/camera-module-setup/)

- Emulating a Raspberry Pi on your Computer with QEMU and Windows

[Emulating a Raspberry Pi on your Computer with QEMU and Windows](http://www.pcsteps.com/1199-raspberry-pi-emulation-for-windows-qemu/)

I confirm that it works and covers all pitfalls.  It feels very slow to use
because it is limited by 256mb of allocated RAM.  The advantage of emulating the
Pi on a computer is that the img file can be modified directly.  A custom img
with updated software and all of your programs can then be copied to your SD
card.

### Build a Retro Game system

The RetroPie project aims to turn a Raspberry Pi into a game system.  It
includes an interface called emulationstation and can emulate many of the game
consoles from 1977 to 1998.

To install RetroPie on top of default Raspbian run these commands:

```
sudo apt-get update
    
git clone git://github.com/petrockblog/RetroPie-Setup
    
cd RetroPie-Setup
    
sudo ./retropie_setup.sh
```

The games will need to be copied into the appropriate folder before the console
will appear in the menu.  Logout to the terminal and run this command:

```
emulationstation
```

A popular alternative to this project is to build a RetroPie into a handheld
case using 3D printed cases and a tiny screen.

[Official RetroPie Website](http://blog.petrockblock.com/retropie/)

[3D printing project for a GameBoy style case](http://www.thingiverse.com/thing:382485)

[Micro Arcade Cabinet](https://www.youtube.com/watch?v=5npkz0xY1fo)

### Build your own ''cloud'' server

The term cloud has been confusing the majority of computer users since its
creation.  It simply means you are putting your private data on someone else's
server.  Since you cannot verify that their interests are in your best interest,
the majority of cloud based services cannot be trusted.  You could build your
own cloud!  I will suggest Freedom Box.  It acts as a cloud and more.

[FreedomBox Foundation](https://freedomboxfoundation.org/)

### Talk with all of your friends at once

You can run a server on your Raspberry Pi called mumble that will allow your
friends to all connect and talk to each other at once.

[Mumble Server forum post](https://www.raspberrypi.org/forums/viewtopic.php?t=8615)

### Design your own case

If you have access to a 3D printer or some spare legos, you can make your own
cases.  You can use any 3D modeling software to design your own 3D shapes to
protect your Raspberry Pi.  Here are some examples of cases that others have
made:

[8 Interesting DIY RPi Case Ideas](http://www.makeuseof.com/tag/8-interesting-diy-raspberry-pi-case-ideas/)

[Thingiverse 3D models Raspberry Pi Results](http://www.thingiverse.com/search?q=raspberry+pi&sa=)

### Try a program out in space

The AstroPi project put some Raspberry Pi computers on the International Space
Station.  You can build a duplicated device using a 3D printer, a Raspberry Pi,
and a Sense Hat.  There are programming competitions regularly that you can
enter.  Your Python experiment can be carried out in space.  The Raspberry Pis
in space even have their own twitter accounts that you can browse.

https://astro-pi.org/

https://www.raspberrypi.org/blog/astro-pi/

https://twitter.com/astro_pi_ir

https://twitter.com/astro_pi_vis

https://vimeo.com/157627149

### Control your stereo over wifi

How cool would it be to use your phone to control the stereo?  You can do that
with the Raspberry Pi.  Put all of your music on a storage device.  Connect your
music collection to your Pi.  Install and configure mpd (Music Player Daemon) on
your Pi.  Connect your Pi to the stereo.  Connect your phone to your Pi through
an MPD app such as MPoD or MPDroid.

```
# Update software repositories, remove unnecessary software, and install mpd.

sudo apt-get update

sudo apt-get remove -y pulseaudio wolfram-engine wolframscript scratch # Removing pulseaudio fixes the volume control problem.  Removing wolfram and scratch speeds up upgrade time.

sudo apt-get upgrade -y

sudo apt-get install -y mpd mpc

# Change ownership of mpd folders to user mpd and group audio.

sudo chown mpd:audio -R /var/lib/mpd

sudo chown mpd:audio -R /var/log/mpd

# Change the settings for mpd.

sudo nano /etc/mpd.conf

# Add a drive formatted with ext4 containing music files.

# Symlink the music drive to the mpd directory.

sudo ln -s /mnt/music1/Audio /var/lib/mpd/music/

# Change the ownership properties of the mounted drive.

sudo chown mpd:audio -R /mnt/music1

# Restart mpd

sudo service mpd restart

# Update mpd database

mpc update --wait

# Check the progress of the database or look for errors.

tail -n 30 /var/log/mpd/mpd.log

```

http://elinux.org/Rpi_Music_Player_Daemon


### Build a media center

Kodi is a powerful media center that can be installed on your Raspberry Pi.  You
can view your video files from a hard drive or stream files from the web.  I
have had the most success with OSMC which can be installed directly from NOOBS
with an Internet connection.

[OSMC](https://osmc.tv/)


### Build your own tablet

The Raspberry Pi has released a 7 inch touch screen.  Connect the cables to the
Pi, add power, and you have a tablet.

https://www.raspberrypi.org/products/raspberry-pi-touch-display/

### Virtual Network Computing (VNC)

VNC can be used with nearly all computer systems including GNU/Linux, iOS, Mac,
and Windows.  It is a way to share control of a computer across a network or the
Internet.  Today, it is most commonly used for tech support from remote sites.
VNC software can be installed with these commands:

```
sudo apt-get install tightvncserver xtightvncviewer
```

A VNC server can be started with this command:

```
vncserver :1 -geometry 1920x1080 -depth 24
```

Other computers or phones on your network can connect to your Raspberry Pi with
the proper credentials using your local IP address.  IPv4 addresses are four
sets of numbers separated by periods.  An example of an IP address is
192.168.1.58.  Your local IP address can be found using the command:

```
ifconfig | grep inet
```

https://www.raspberrypi.org/documentation/remote-access/vnc/


### Build a surveillance system

Build your own motion detection cameras and have them email you when someone
walks near your car.  Create a camera that emails you a picture of your desk
every hour.  The possibilities are endless.


### What should I wear today?

Create a system to check the temperature and humidity outside.  Based on that
information, the Raspberry Pi could email you what you should wear to stay warm
throughout the year.


### Create interactive installation art

Many artists have included Raspberry Pis into their work.  One of the most
tranquil of such projects is called ''Lichen Ohms Seriatim'' located in
Cambridge, United Kingdom.  Participants carry around a Raspberry Pi with a
screen, bluetooth adapter, headphones, and a battery in a clear plastic
container.   The sounds change as they approach bluetooth beacons referred to as
''lichens.''  This creates an immersive audio/video experience.

https://www.raspberrypi.org/blog/lichen-beacons/

http://www.ludions.com/projects/lichens/


### Build a supercomputer

You can create a [beowulf system](https://en.wikipedia.org/wiki/Beowulf_cluster)
by connecting a bunch of computers together using network cables, GNU/Linux, and
software to make them act as one.

http://www.zdnet.com/article/build-your-own-supercomputer-out-of-raspberry-pi-boards/

[33 Raspberry Pi Cluster](http://coen.boisestate.edu/ece/research-areas/raspberry-pi/)

[64 Raspberry Pi Cluster](http://www.southampton.ac.uk/mediacentre/features/raspberry_pi_supercomputer.shtml)

[GCHQ's 66 Raspberry Pi Cluster](http://www.gchq.gov.uk/press_and_media/news_and_features/Pages/GCHQs-Raspberry-Pi-Bramble.aspx)

[Pi Zero OTG Cluster](http://blog.alexellis.io/pizero-otg-swarm/)

[Dramble](https://www.pidramble.com/) is a 5 RPi Drupal cluster that can be used
to teach ansible.


### Participate with an open source project

Another great way to get more experience is to find a python script on github,
make a github account, and fork the project.  To fork a project, you can take
someone else's program, make changes, and make it your own; or you can make a
change, and submit the change back to the original project.  Even changing a
simple grammar mistake is a great first move.




## Problems and Solutions That Worked for Me

This section is not a comprehensive troubleshooter for a Raspberry Pi, but it
gives some examples of the problem solving skills that will be beneficial to
your journey into microcomputers.  When I bought my model B, a lot of problems
had not been worked out.  Compromises, workarounds, and hacks had to be
implemented to accomplish some goals.  Many of these problems have been solved
with the new line of Raspberry Pis including the A+, B+, 2 B, Zero, and 3 B.

- Low resolution video

This happens with kids ofen.  The quick solution is to reboot.  Click on the
menu in the top left > Logout > Reboot.

This happens when you first plug in the Raspberry Pi with the power before the
HDMI.  If you change the order of operations to HDMI and then power, the boot
process will automatically identify the video source and give provide optimal
resolution.

- Wireless Drivers

Wireless adapters do not always work.  This is because the hardware manufacturer
has closed source, proprietary drivers.  Some brands work very well and others
require extra work to use them.  After doing too much of the extra work, I
always look up the chipset of compatible wireless cards BEFORE I buy a new one.
Atheros chipsets are nearly always compatible.  The packaging rarely says the
name of the chipset so you always have to
[look it up](https://wikidevi.com/wiki/List_of_Wi-Fi_Device_IDs_in_Linux).

- Peripheral power / Powered USB Hub

The B has two USB ports.  I need to plug in a keyboard, a mouse, and a wifi
adapter.  I could plug in the keyboard and mouse at the same time and use it
perfectly with a wired ethernet connection.  I could unplug the keyboard, plug
in the wifi, search for networks.  To enter in a password, I would have to
unplug the mouse, plug the keyboard in, type the password, and then plug in the
mouse.  Just after I got a valid IP address, the wifi adpater would lose power.
It would start up again, connect, and lose power.  This loop would continue
until I unplugged it.  I ordered a powered USB hub off amazon.  Once that
arrived, I could plug in a keyboard, mouse, wifi adapter, and two storage
devices.  The best part about the powered USB hub is that you can power the
Raspberry Pi with a MicroUSB to USB cable.  The drawback after this is that I
was using much more power then before.  I was very surprised when I tried the B+
with four USB slots.  On the B+, I plugged in keyboard, mouse, and wifi directly
in and it worked perfectly.

- Corrupted SD Cards

The operating system traditionally uses either a SD card or a microSD card.  The
firmware of the first production run ruined many SD cards.  The firmware can be
updated and it eventually got better.  I had been running various GNU/Linux
operating systems off of 16GB flash drives for many years at this point.  After
corrupting the same SD card many times, I gave up on the SD card.  I had to use
it to boot from, but I did not have to run the system off of it.  Default
Raspbian has two partitions in its .img file.  One is a boot and the other is
the root.  I modified the boot configuration to boot from /dev/sdb2 instead of
/dev/sda2.  I then used dd to copy the Raspbian img to a flash drive.  That one
still works.

- Audio pops

One of the projects I made turned my Raspberry Pi model B into an mp3 player for
my hi-fi stereo.  I could control it with my iPhone over the network.
Everything talked perfectly together.  The only problem I had was that there
would be a loud pop between each track.  Not only is this annoying, but it could
damage my speakers.  The problem was well known on the Internet and by the
developers.  The problem was that the power would turn off when not in use and
then turn back on.  The power could not be left on using ALSA the default audio
interface on Raspbian.  I solved this problem by installing PulseAudio.  I
configured pulse to remain always on.  This solved my problem.  The Raspberry Pi
B+ and 2 B fixed this problem.

- No HDMI Video Output

I did a programming workshop using my model B.  I introduced what we were doing
on a TV with the Pi.  Later that day, I took it back out and I could not get any
output from the HDMI.  After troubleshooting a few things, it went back in the
bag.  I later give it to my tech team to try to solve the problem.  They
researched ways to troubleshoot the HDMI, they took off the case, and got it to
work.  This was reproducible.  That official case has since been replaced with
legos.

- No hardware clock

Desktop computers typically have a coin sized battery attached to the
motherboard to keep the clock running on the BIOS.  When the Rapsberry Pi gets
turned off, it loses track of time.  When connected to the Internet, this should
not matter as it will get the correct time from a server.  For offline projects,
you must keep this in mind if your program uses specified times.  As a work
around, I boot up the system, set the time manually, reboot, and then the clock
is correct.  An example of this code is:

```
sudo date -s "14 APR 2053 15:34:00"
```


- Language defaults

When installing from NOOBS and even if the language is correctly set at the
bottom, sometimes the language and keyboard is still incorrect with Raspbian.
There is a GUI tool that can help configure this at the Raspberry Pi menu >
Preferences > Raspberry Pi Configuration > Localisation.  I use Set Locale, Set
Timezone, and Set Keyboard in that menu.

To check localization settings, open a terminal and run this command:

```
locale
```

If settings are not correct, you can run this command (my preferences are
English United States UTF-8):

```
sudo update-locale LC_ALL=en_US.UTF-8 LANG=en_US.UTF-8
```




## Raspberry Pi Giveaway

We will pick an almost random number using Python.  Everyone gets a number 0 -
n.

```
from random import randint

n = 30 # 31 participants because 0 is a number.

print(randint(0,n))
```

The winner gets a Raspberry Pi!

If you did not win, you can buy the one I did this presentation with at cost.



## Encode QR Code

We can encode a QR code offline on the Raspberry Pi using qrencode.

To install qrencode on the pi run this command:

```
sudo apt-get update && sudo apt-get install -y qrencode
```

We will encode a QR code of this website to a PNG and then display the QR code
with these two commands:

```
qrencode -o qrcode.png 'https://github.com/TechnologyClassroom/RaspberryPiProgrammingWorkshop'

feh -F qrcode.png 
```

For more ideas on using qrencode, check out this
[Linux Magazine link](http://www.linux-magazine.com/Online/Features/Generating-QR-Codes-in-Linux).




## Resources
<!-- replace amazon links with DRM-free ebook links. More at https://ssearch.oreilly.com/?q=raspberry+pi and https://ssearch.oreilly.com/?q=linux more at more at https://ssearch.oreilly.com/?q=python -->
This section contains websites and books for everything you ever wanted to know
about the Raspberry Pi, GNU/Linux, Python, Processing, and Computer Vision.

Raspberry Pi Links:

- [RPi Hub on eLinux](http://elinux.org/RPi_Hub)
- [Official Raspberry Pi website](http://www.raspberrypi.org/)
- [Raspberry Pi Subreddit](http://www.reddit.com/r/raspberry_pi/)
- [Raspberry Pi projects from Make Magazine](http://makezine.com/category/technology/raspberry-pi/?post_type=projects)
- [Ask questions on RPi Stack Exchange](http://raspberrypi.stackexchange.com/)
- [RPi channel on Instructables](http://www.instructables.com/tag/type-id/category-technology/channel-raspberry-pi/)
- [RPi tags on Instructables](http://www.instructables.com/tag/type-id/?sort=none&q=raspberry+pi)
- [RPi contest on Instructables](http://www.instructables.com/contest/RaspberryPi/)
- [RasPi.TV blog](http://raspi.tv)
- [Raspberry Pi Spy](http://www.raspberrypi-spy.co.uk)
- [RPi tags on LifeHacker](http://lifehacker.com/tag/raspberry-pi)
- [RPi tags on Hackaday](http://hackaday.com/tag/raspberry-pi/)
- [Raspberry Pi news on Google News](http://news.google.com/news?gl=us&pz=1&ned=us&hl=en&q=raspberry+pi)
- [RPi Beginner channel on Youtube](http://www.youtube.com/user/RaspberryPiBeginners/videos)
- [RPi playlist on Youtube](http://www.youtube.com/playlist?list=PLI2skf6QZ_a3aAhRn1g_lknX-NHgmp14X)
- [RaspberryPiliz channel on Youtube](http://www.youtube.com/user/raspberrypiliz/videos)
- [Raspberry Pi Pod Podcast](http://www.recantha.co.uk/blog/)
- [RasPiFeed](http://raspifeed.com/)
- [Pi Cases Subreddit](https://www.reddit.com/r/picases)
- [Projects from Raspberry Pi.org](https://www.raspberrypi.org/resources/make/)
- [Program beats with Sonic Pi](http://sonic-pi.net/)
- [Programming music with Supercollider and Overtone on the Pi](http://sam.aaron.name/2012/11/02/supercollider-on-pi.html)
- [Node-RED "a visual tool for wiring the Internet of Things"](http://nodered.org/)
- [Free Video Presentation: Using Raspberry Pi and Arduino to survive a zombie apocalypse By Simon Monk](https://www.oreilly.com/ideas/using-your-maker-skills-to-survive-a-zombie-apocalypse)
- [Wolfram cloud based programming language and Mathematica have free versions included on Raspbian.](http://www.wolfram.com/raspberry-pi/)
  For more information, see the
  [wolfram reference](http://reference.wolfram.com/language/).
  
Raspberry Pi Books:

- [MagPi Magazine - Free digital magazines](https://www.raspberrypi.org/magpi/issues/)
- [Raspberry Pi Geek Magazine](http://www.raspberry-pi-geek.com/)
- [Make: Getting Started with Raspberry Pi](https://www.amazon.com/Getting-Started-Raspberry-Introduction-Fastest-Selling/dp/1680452460/)
- [Make: a Raspberry Pi-Controlled Robot: Building a Rover with Python, Linux, Motors, and Sensors](https://www.amazon.com/Make-Raspberry-Pi-Controlled-Robot-Building/dp/1457186039)
- [Adventures in Minecraft](http://www.amazon.com/Adventures-Minecraft-David-Whale/dp/111894691X/)
- [Learn to Program with Minecraft: Transform Your World with the Power of Python](http://www.amazon.com/Learn-Program-Minecraft-Transform-Python/dp/1593276702/)
- [FREE Raspberry Pi User Guide](http://www.cs.unca.edu/~bruce/Fall14/360/RPiUsersGuide.pdf)
- [FREE Raspberry Pi: Measure, Record, Explore.](https://leanpub.com/RPiMRE)
- [Programming the Raspberry Pi, Second Edition: Getting Started with Python](http://www.amazon.com/gp/product/1259587401/)
- [Make: Getting Started with Raspberry Pi: Electronic Projects with Python, Scratch, and Linux](http://www.amazon.com/Make-Raspberry-Electronic-Projects-Pocket-Sized/dp/1457186128/)
- [Make: Action: Movement, Light, and Sound with Arduino and Raspberry Pi](http://www.amazon.com/Make-Action-Movement-Arduino-Raspberry/dp/1457187795/)
- [Raspberry Pi Cookbook](http://www.amazon.com/Raspberry-Pi-Cookbook-Simon-Monk/dp/1449365221/)
- [Learning Python with Raspberry Pi](https://www.amazon.com/Learning-Python-Raspberry-Alex-Bradbury/dp/1118717058)
- [Programming the Raspberry Pi, Second Edition: Getting Started with Python](https://www.amazon.com/Programming-Raspberry-Pi-Second-Edition/dp/1259587401/)
- [Make a Raspberry Pi-Controlled Robot: Building a Rover with Python, Linux, Motors, and Sensors By Wolfram Donat](http://shop.oreilly.com/product/0636920031994.do)
- [Make: Action - Movement, Light, and Sound with Arduino and Raspberry Pi By Simon Monk](http://shop.oreilly.com/product/0636920031901.do)
- [Raspberry Pi For Kids For Dummies By Richard Wentk](http://shop.oreilly.com/product/9781119049517.do)
- [Raspberry Pi Server Essentials By Piotr J. Kula](http://shop.oreilly.com/product/9781783284696.do)
- [Raspberry Pi Projects for Kids, 2nd Edition By Daniel Bates](http://shop.oreilly.com/product/9781785281525.do)
- [Getting Started With Raspberry Pi, 3rd Edition: An Introduction to the Fastest-Selling Computer in the World By Shawn Wallace, Matt Richardson](http://shop.oreilly.com/product/0636920031253.do)
- [Raspberry Pi User Guide By Gareth Halfacree, Eben Upton](http://shop.oreilly.com/product/9781118464465.do)
- [Raspberry Pi Hacks: Tips & Tools for Making Things with the Inexpensive Linux Computer By Ruth Suehle, Tom Callaway](http://shop.oreilly.com/product/0636920029083.do)
- [Free Video Presentation: Intro to Raspberry Pi: be prepared to be inspired to make awesome things By Ed Snajder](http://www.oreilly.com/pub/e/2650)
- [Linux for Makers: Understanding the Operating System That Runs Raspberry Pi and Other Maker SBCs By Aaron Newcomb](http://shop.oreilly.com/product/0636920031338.do)
- [Pay-What-You-Want RPi: Measure, Record, Explore By Malcolm Maclean](https://leanpub.com/RPiMRE)

Programming Links:

- [Learn Programming Subreddit](http://www.reddit.com/r/learnprogramming)
- [Daily Programmer Subreddit](http://www.reddit.com/r/dailyprogrammer)
- [Programming Challenges](http://www.reddit.com/r/programmingchallenges)
- [Free programming books from O'Reilly](http://www.oreilly.com/programming/free/)
- [Free resources from O'Reilly](http://www.oreilly.com/free/)

Python Links:

- [Codecademy's Python track](http://www.codecademy.com/tracks/python)
- [DataCamp's Python Track](https://www.datacamp.com/onboarding/learn?from=home&technology=python)
- [LearnPython.org](http://www.learnpython.org)
- [Python Subreddit](http://www.reddit.com/r/python)
- [pyNES allows you to write original Nintendo games in Python](http://gutomaia.net/pyNES/)
- [Invent With Python](http://inventwithpython.com/index.html)
- [Python 3 Documentation](https://docs.python.org/3/download.html)

Python Books:

- [FREE Make Games with Python MagPi ebook](https://www.raspberrypi.org/magpi/issues/essentials-games-vol1/)
- [FREE Programming Book](http://straightedgelinux.com/blog/python/html/index.html)
- [FREE Programming Book epub and examples](http://straightedgelinux.com/blog/python/)
- [FREE Functional Programming in Python By David Mertz](http://www.oreilly.com/programming/free/functional-programming-python.csp?cmp=em-prog-free-na-lgen_safari_20160929)
- [List of free Python books online](https://github.com/vhf/free-programming-books/blob/master/free-programming-books.md#python)
- [FREE Snake Wrangling for Kids](http://www.briggs.net.nz/snake-wrangling-for-kids.html)
- [Python for Kids: A Playful Introduction to Programming](http://www.amazon.com/gp/product/1593274076/)
- [Teach Your Kids to Code: A Parent-Friendly Guide to Python Programming](http://www.amazon.com/Teach-Your-Kids-Code-Parent-Friendly/dp/1593276141/)
- [Python Programming for the Absolute Beginner](https://www.amazon.com/gp/product/1435455002/)
- [Hello World! Computer Programming for Kids and Other Beginners](https://www.amazon.com/gp/product/1933988495/)
- [Invent Your Own Computer Games with Python By Al Sweigart](http://shop.oreilly.com/product/9781593277956.do)
- [Python For Kids For Dummies By Brendan Scott](http://shop.oreilly.com/product/9781119093107.do)
- [Instant Pygame for Python Game Development How-to By Ivan Idris](http://shop.oreilly.com/product/9781782162865.do)

Processing Links:

- [Processing Raspberry Pi Wiki](https://github.com/processing/processing/wiki/Raspberry-Pi)
- [Processing home page - includes download links and documentation](https://processing.org/)
- [Online interactive p5.js tutorial through Processing.org.](http://hello.processing.org/)
  If you want more Daniel Sheffman, check out
  [his programming videos on youtube](https://www.youtube.com/user/shiffman/videos)
  and
  [his extensive p5.js vimeo playlist](https://vimeo.com/channels/learningp5js).
- [Processing subreddit](http://www.reddit.com/r/dailyprogrammer) 
- [Online interactive p5.js tutorial through Khan Academy](https://www.khanacademy.org/computing/hour-of-code/hour-of-drawing-code/v/welcome-hour-of-code)
- [Gallery of examples from Hello.Processing](http://hello.processing.org/gallery/)
- [Installing Processing on the Raspberry Pi](http://cagewebdev.com/index.php/raspberry-pi-running-processing-on-your-raspi/)
- [OpenProcessing is an online gallery of Processing sketches and code](http://www.openprocessing.org/)
- [Free MOOC Creative Coding from Future Learn that uses a Processing Curriculum](https://www.futurelearn.com/courses/creative-coding/)
- [Configuring Processing with the Python language.](https://github.com/jdf/processing.py#python-mode-for-processing)

Processing Books and videos for purchase:

- [Make: Getting Started with Processing - A Hands-On Introduction to Making Interactive Graphics By Casey Reas, Ben Fry](http://shop.oreilly.com/product/0636920031406.do)
- [Make: Getting Started with Processing.py - Making Interactive Graphics with Python's Processing Mode By Allison Parrish, Ben Fry, Casey Reas](http://shop.oreilly.com/product/0636920031703.do)
- [Make: Getting Started with p5.js - Making Interactive Graphics in JavaScript and Processing By Lauren McCarthy, Casey Reas, Ben Fry](http://shop.oreilly.com/product/0636920032076.do)
- [The SparkFun Guide to Processing: Create Interactive Art with Code By Derek Runberg](http://shop.oreilly.com/product/9781593276126.do)
- [Learning Processing, 2nd Edition: A Beginner's Guide to Programming Images, Animation, and Interaction By Daniel Shiffman](http://shop.oreilly.com/product/9780123944436.do)
- [Processing 2: Creative Coding Hotshot By Nikolaus Gradwohl](http://shop.oreilly.com/product/9781782166726.do)
- [Processing 2: Creative Programming Cookbook By Jan Vantomme](http://shop.oreilly.com/product/9781849517942.do)
- [Free Nature of Code By Daniel Shiffman](http://natureofcode.com/book/)
- [Video: Processing and Arduino in Tandem: Creating Your Own Digital Art Tools By Joseph Gray](http://shop.oreilly.com/product/0636920013310.do)
- [Video: Processing and Arduino in Tandem: Video Mixer By Joseph Gray](http://shop.oreilly.com/product/0636920018353.do)
- [Video: Processing and Arduino in Tandem: Audio Visualizer By Joseph Gray](http://shop.oreilly.com/product/0636920018377.do)

Computer Vision Links:

- [simplcv](http://simplecv.org/)
- [OpenCV](http://opencv.org/)
- [opencv-python tutorials](http://docs.opencv.org/3.0-beta/doc/py_tutorials/py_tutorials.html)
- [Free PDF book: Programming Computer Vision with Python](http://programmingcomputervision.com/downloads/ProgrammingComputerVision_CCdraft.pdf)
- [Free Video Presentation: Training Intelligent Camera Systems with Python and OpenCV By Joseph Howse](http://www.oreilly.com/pub/e/3077)

Computer Vision Books:

- [Pay-What-You-Want Instant Raspberry Pi Computer Vision By Ashwin Pajankar](https://leanpub.com/InstantRPiCV)
- [Practical Computer Vision with SimpleCV: The Simple Way to Make Technology See By Kurt Demaagd, Anthony Oliver, Nathan Oostendorp, Katherine Scott](http://shop.oreilly.com/product/0636920024057.do)
- [OpenCV for Secret Agents By Joseph Howse](http://shop.oreilly.com/product/9781783287376.do)
- [Learning OpenCV 3 Computer Vision with Python, 2nd Edition By Joe Minichino, Joseph Howse](http://shop.oreilly.com/product/9781785283840.do)
- [OpenCV Computer Vision with Python By Joseph Howse](http://shop.oreilly.com/product/9781782163923.do)
- [OpenCV with Python By Example By Prateek Joshi](http://shop.oreilly.com/product/9781785283932.do)
- [Learning OpenCV 3: Computer Vision in C++ with the OpenCV Library By Adrian Kaehler, Gary Bradski](http://shop.oreilly.com/product/0636920044765.do)
- [OpenCV 3.0 Computer Vision with Java By Daniel Lelis Baggio](http://shop.oreilly.com/product/9781783283972.do)
- [Learning Image Processing with OpenCV By Gloria Bueno Garcia, Oscar Deniz Suarez, Jose Luis Espinosa Aranda, Jesus Salido Tercero, Ismael Serrano Gracia, Noelia Vallez Enano](http://shop.oreilly.com/product/9781783287659.do)
- [Learning OpenCV: Computer Vision with the OpenCV Library By Gary Bradski, Adrian Kaehler](http://shop.oreilly.com/product/9780596516130.do)
- [Instant OpenCV Starter By Jayneil Dalal, Sohil Patel](http://shop.oreilly.com/product/9781782168812.do)
- [OpenCV 3 Blueprints By Joseph Howse, Steven Puttemans, Quan Hua, Utkarsh Sinha](http://shop.oreilly.com/product/9781784399757.do)
- [OpenCV with Python Blueprints By Michael Beyeler](http://shop.oreilly.com/product/9781785282690.do)
- [OpenCV 2 Computer Vision Application Programming Cookbook By Robert Laganiere](http://shop.oreilly.com/product/9781849513241.do)
- [OpenCV By Example By Prateek Joshi, David Millan Escriva, Vinicius Godoy](http://shop.oreilly.com/product/9781785280948.do)
- [OpenCV Computer Vision Application Programming Cookbook Second Edition By Robert Laganiere](http://shop.oreilly.com/product/9781782161486.do)
- [OpenCV Essentials By Oscar Deniz Suarez, Mª del Milagro Fernandez Carrobles, Noelia Vallez Enano, Gloria Bueno Garcia, Ismael Serrano Gracia, Julio Alberto Paton Incertis, Jesus Salido Tercero](http://shop.oreilly.com/product/9781783984244.do)
- [OpenCV Computer Vision Application Programming By Sebastian Montabone](http://shop.oreilly.com/product/110000051.do)
- [Mastering OpenCV with Practical Computer Vision Projects By Shervin Emami, Khvedchenia Levgen, Naureen Mahmood, Jason Saragih, Roy Shilkrot, David Millan Escriva, Daniel Lelis Baggio](http://shop.oreilly.com/product/9781849517829.do)
- [Android Application Programming with OpenCV 3 By Joseph Howse](http://shop.oreilly.com/product/9781785285387.do)
- [Android Application Programming with OpenCV By Joseph Howse](http://shop.oreilly.com/product/9781849695206.do)
- [OpenCV Android Programming By Example By Amgad Muhammad](http://shop.oreilly.com/product/9781783550593.do)
- [Mastering OpenCV Android Application Programming By Salil Kapur, Nisarg Thakkar](http://shop.oreilly.com/product/9781783988204.do)
- [Instant OpenCV for iOS By Alexander Shishkov, Kirill Kornyakov](http://shop.oreilly.com/product/9781782163848.do)
- [Arduino Computer Vision Programming By Ozen Ozkaya, Giray Yillikci](http://shop.oreilly.com/product/9781783552627.do)



<br>
<br>

This guide was made with a laptop running GNU/Linux, various Raspberry Pi
models, and countless hours of volunteer work and tinkering from open source
programmers.

Python is one of the most fun programming languages.  Remember to have fun with
it and follow your imagination.

[back to top](https://github.com/TechnologyClassroom/RaspberryPiProgrammingWorkshop#raspberrypiprogrammingworkshop)

<a rel="license" href="http://creativecommons.org/licenses/by-sa/4.0/"><img alt="Creative Commons License" style="border-width:0" src="https://i.creativecommons.org/l/by-sa/4.0/88x31.png" /></a><br>
Copyright © Michael McMahon 2015-2018.  Except where otherwise specified, the
text on
[RaspberryPiProgrammingWorkshop](https://github.com/TechnologyClassroom/RaspberryPiProgrammingWorkshop/)
by Michael McMahon is licensed under the
[Creative Commons Attribution-ShareAlike License 4.0 (International) (CC-BY-SA 4.0)](https://creativecommons.org/licenses/by-sa/4.0/).
