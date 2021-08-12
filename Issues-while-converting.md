Here is a list of issues encountered while converting the entirety of the [OpenAlea folder](https://github.com/openalea/openalea) folder to Python 3.6.7 and PyQt 5.15.4 : 

We applied a 2to3 filter to automatically find and update most of the outdated Python 2 content to Python 3.
The changes where done in order to make the ```visualea``` command work in shell, but the work was not finished. 

Resolved issues : 

- Most of the ImportError with the ```import smth``` you may encounter will be solved if you change it to : ```from openalea.[package] import smth```.

- Some signal uses the old version of connect : ```self.connect(self.package, SIGNAL(trigger), self.action)```. In those cases you need to change it : ```self.package.trigger.connect(self.action)```. It normally should work.

- Some packages are not included in the base distribution and will need to be added to the base setup. This is the case for qtconsole and with some configurations ipython may be needed.

- You may also get a C++ error ```Segmentation fault (Core Dump)```. In this case you may need to run ```ipython``` then : 
```
%gui qt
%run visualeagui
```
You will need replace the visualeagui file with the file you need to test, and it will give the detailed error message, instead of just giving you a ```Core dumped``` error. 
Be careful though : if the file you need to run launch at any moment a Ipython process, this will not work.

