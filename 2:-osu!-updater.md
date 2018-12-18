# Fixing the osu! updater
If you are on Ubuntu 18.04 (or an equivalent distro), you may ignore this.
## tl:dr
Clone the repo, and run `updaterfix.sh` as root.
## How I came to the conclusion that 18.10 breaks the osu! updater.
I saw another user having the same issues that i was with the updater, and i noted the fact that they were also using Ubuntu 18.10. 

I then decided to try the updater on 18.04, and voila. It works perfectly. I did some research and found out that 18.04 and 18.10 use different versions of gnutls. 

So, I wrote a script to downgrade it and it works perfectly.

## The script
`mkdir gnutlsfix
cd gnutlsfix
wget http://archive.ubuntu.com/ubuntu/pool/main/g/gnutls28/libgnutls30_3.5.18-1ubuntu1_amd64.deb
wget http://archive.ubuntu.com/ubuntu/pool/main/g/gnutls28`

This portion of the script makes a temporary directory and downloads the files necessary, so we can progress.

`libgnutls30_3.5.18-1ubuntu1_i386.deb
dpkg -i libgnutls30_3.5.18-1ubuntu1_amd64.deb libgnutls30_3.5.18-1ubuntu1_i386.deb
apt-mark hold libgnutls30_3:i386
apt-mark hold libgnutls30_3:amd64`

This portion is responsible for actually installing the packages, and telling `apt` to not upgrade the packages. You wouldnt want it to be broken again, now do you?
The last part removes the temporary directory.