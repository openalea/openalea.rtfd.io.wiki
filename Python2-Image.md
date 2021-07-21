## Summary
- [What is the Python2 image](https://github.com/openalea/openalea.rtfd.io/wiki/Python2-Image#what-is-the-python2-docker-image-)
- [Uses](https://github.com/openalea/openalea.rtfd.io/wiki/Python2-Image#Uses)
- [Import the image](https://github.com/openalea/openalea.rtfd.io/wiki/Python2-Image#How-to-import-the-image)

## What is the Python2 Docker image ?

With the Python3 update, most packages are currently moving into their Python3 version, and those in Python2 are no longer usable nor maintained. In order to get a stable legacy version of OpenAlea, we created this Docker image which contains all working modules at the times of Ubuntu 14.04 under Python2.

This version lacks some functionalities of future versions and will not receive any update, but you will be able to use it to quickly make old models work, or use OpenAlea while we are updating to Python3.

A Python3 image will be available later on to do the same with Python3.

## Uses
[WIP]

Once imported, the Python2 OpenAlea image will allow you to run all OpenAlea functionnalities from your terminal. No further imports are required.

## How to import the image

Before anything you will need Docker in your machine : 

```
pip install docker
```

Then pull the image from [Docker Hub](https://hub.docker.com/) and start it : 

```
docker pull [image not yet online]
docker run -it --env QT_X11_NO_MITSHM=1 -e DISPLAY=$DISPLAY -v /tmp/.X11-unix:/tmp/.X11-unix [image not yet online]
```

You can now input command in the image as if the command prompt were your Terminal with OpenAlea packages downloaded.

## Practical information

OpenAlea packages with [PPA](https://help.launchpad.net/Packaging/PPA) : 
- [Openalea](https://launchpad.net/~christophe-pradal/+archive/ubuntu/openalea?field.series_filter=trusty)
- [Vplants](https://launchpad.net/~christophe-pradal/+archive/ubuntu/vplants?field.series_filter=trusty)
- [Alinea](https://launchpad.net/~christophe-pradal/+archive/ubuntu/visualea?field.series_filter=trusty)

APT Install : 
- [Matplotlib](https://matplotlib.org/)
- [Software Properties Common]()
- [Xserver](https://www.x.org/releases/X11R7.7/doc/man/man1/Xserver.1.xhtml)
- [Qt4](https://doc.qt.io/archives/qt-4.8/index.html)
- [OpenCV](https://opencv.org/)

You will access the container as a non root user named "MagicUser".