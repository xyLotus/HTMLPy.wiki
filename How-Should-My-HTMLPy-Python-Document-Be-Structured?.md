# How it should look like? 
Simple, you first need to import the libary and it's classes. (`from HTMLPy import Framework, FileStream`)
<br />
<br />
After you did that you'll need to create an instance of the Framework and FileStream class. <br /> (`framework = Framework(); fstream = FileStream()`), <br />
now you should defenetly open an already existing file or create a new one. (`fstream.open(file)` or `fstream.new(file)`) 
<br />
<br />
Then we should first of set the HTML document informational attributes (for example: language, title, charset, author ...). We can use that by using the lang(), title(), charset() & author() all belonging to the Framework() class, the class we will use.
<br />
<br />
Now you can go off and let your creativity do the rest, you may ask how; and that, also, is very simple, you just call the tag you would regulary use in HTML by function from the Framework() class. A list of example and available commands:
<br />
* header(), h()    - text, size, color
* paragraph(), p() - text, color
* code()           - text, color
* table()          - headers: list, cells: list, width: int
<br />
The last thing you'll have to do now is save the document, you can simply do this by using the finish command also belonging to the FileStream() class. <br /> 

(`fstream.finish()`)
