
http://www.learnpython.org/en/Lists

https://developers.google.com/edu/python/utilities#file-system----os-ospath-shutil

https://gist.github.com/sloria/7001839

https://docs.python.org/3/tutorial/stdlib2.html#multi-threading

design pattern:

	http://c2.com/cgi/wiki?PythonSingleton

	https://github.com/faif/python-patterns/blob/master/borg.py

singleton

	http://code.activestate.com/recipes/66531-singleton-we-dont-need-no-stinkin-singleton-the-bo/

code sample

	http://code.activestate.com/recipes/580631-file-comparison-utility-in-python/

reference

	http://c2.com/cgi/wiki?search=python
 
# Classes
# Brief Tour of the Standard Library
## Multi-threading
### Zip file
The following code shows how the high level threading module can run tasks in background while the main program continues to run

`import threading, zipfile`

`class AsyncZip(threading.Thread):`

    `def __init__(self, infile, outfile):`
        `threading.Thread.__init__(self)`
        `self.infile = infile`
        `self.outfile = outfile`

    `def run(self):`
        `f = zipfile.ZipFile(self.outfile, 'w', zipfile.ZIP_DEFLATED)`
        `f.write(self.infile)`
        `f.close()`
        `print('Finished background zip of:', self.infile)`

`background = AsyncZip('mydata.txt', 'myarchive.zip')`

`background.start()`

`print('The main program continues to run in foreground.') `

`background.join()    # Main Wait for the background task to finish`

`print('Main program waited until background was done.')`


### Weak References
Weakref object, Delete object and garbage collection
The weakref module provides tools for tracking objects without creating a reference. When the object is no longer needed, it is automatically removed from a weakref table and a callback is triggered for weakref objects.

`import weakref, gc`

`class A:`
     `def __init__(self, value):`
         `self.value = value`

     `def __repr__(self):`
         `return str(self.value)`

`a = A(10)                   # create a reference`

`d = weakref.WeakValueDictionary()`

`d['primary'] = a            # does not create a reference`

`print (d['primary'])                # fetch the object if it is still alive`

`del a                       # remove the one reference`

`gc.collect()                # run garbage collection right away`

`print (d['primary'])   `      
  
	KeyError: 'primary'
 
