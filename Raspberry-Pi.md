# Building
##Building
##Prerequisites

Make sure to install the required packages for Go to compile properly on your Raspberry Pi.
```bash
$ sudo apt-get install -y mercurial gcc libc6-dev
```

Split your memory on the RPi to its lowest value in raspi-config. (16M). I didn't create a swap file as stated by Dave Chenney through his install of Go. But then again I am running a headless Raspberry Pi with minimal services.

##Install Go

You can always compile your own version of [go] (https://code.google.com/p/go/downloads/list) on Raspberry Pi. But I prefer to use [Dave Cheney tarball] (http://dave.cheney.net/unofficial-arm-tarballs)

Unpack and follow the install instructions and test go.

Since my Raspberry Pi has only a 4GB Sd Card (thats almost full) I installed go on an attached external hard drive.

```bash
cd /mnt/usb
tar -C /mnt/usb -xzf go$VERSION.$OS-$ARCH.tar.gz
```

Make adjustments to your ~.profile. $GOPATH is used by joewalnes install in the next step so I included it here too.
**.profile**
```bash
if [ -d "/mnt/usb/go" ]; then
	export GOROOT=/mnt/usb/go
	export GOPATH=$GOROOT
	export PATH=$PATH:$GOROOT/bin
fi

```

##Building websocketd

Follow the instructions from [git:joewalnes] (https://github.com/joewalnes/websocketd/wiki/Working-on-the-code) and substitute your PATHS to the install dir.
**DONT MAKE THE FILE JUST YET**

```bash
$ mkdir -p $GOPATH/src/github.com/joewalnes
$ cd $GOPATH/src/github.com/joewalnes
$ git clone https://github.com/joewalnes/websocketd
$ cd websocketd
```

##Edit Makefile

Edit the Makefile in the websocketd source dir to your own go version beacuse by default he uses a AMD64 build of go. It will look something like this.

**Makefile**
```bash
##Go installation config.
#GO_VERSION=1.1.2.linux-amd64
#GO_DOWNLOAD_URL=http://go.googlecode.com/files/go$(GO_VERSION).tar.gz

GO_VERSION=1.2.linux-arm~multiarch-armv6-1
GO_DOWNLOAD_URL=http://dave.cheney.net/paste/go$(GO_VERSION).tar.gz
```

##Make

Now go ahead and build websocketd
```bash
$ make
./go get ./go-workspace/src/github.com/joewalnes/websocketd
./go fmt github.com/joewalnes/websocketd/libwebsocketd github.com/joewalnes/websocketd
./go build
$ ./websocketd
```

Thanks for your hard work Joe and Alex Sergeyev!

**NOTE**
if you have to build it again. Check the [Dave Cheney tarball] (http://dave.cheney.net/unofficial-arm-tarballs) for the correct version.

# Running
Websocketd ARM server works well on Raspberry Pi (Model B).

###Chrome
Does not need JQuery. Works with javascript alone.

Tested on...
`Chromium v32.0.1700.107, Ubuntu 13.10, JavaScript V8 3.22.24.17`

###Firefox
**onmessage** does not make it to javascript in web browser client Firefox v27 in Ubuntu 13.10.
All you will receive is blank messages from javascript in a Firefox browser. The onmessage recieves something in the --devconsole but only a blank line is shown. Javascript recieves nothing in the html file.

Your web page must use **JQuery** (tested with **JQuery v1.10.2**) with **Firefox v27+**. otherwise you will receive blank/no messages from websocketd

####Files Modified
**count.sh** - NO CHANGES (same as example provided in Ten Minute Tutorial).

**count.html** CHANGES MADE (adjustments from Ten Minute Tutorial version)

1. Add to head in html

`<script src="http://code.jquery.com/jquery-1.11.0.min.js"></script>`

2. Comment Out Javscript, add JQuery.

`// document.getElementById('count').innerText = event.data;`
`$('#count').html(event.data);`