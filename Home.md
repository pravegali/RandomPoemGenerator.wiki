Welcome to the RandomPoemGenerator wiki!

Steps followed:

1. Did a little research on how to store the configuration file. Figured, Dictionary can be used. And also spent some time to figure the solution. 
2. Also, have to sketch an outline of the project going to look like. Wanted to use WEB Api functionality. 
3. Spend some time to sketch the architecture of this app. 
4. Development. 
5. Unit Tested multiple times using different CFG files. 


Design/Process flow:

1. A html page acts as user interface. Provides functionality of uploading a text file. 
2. A webapi stores that file on the server, and retrieves a string[] from that file using File.ReadAllLines(). 
3. The webAPI creates a Model  object, passing the string[] to the constructor and calls a Method to generate a random poem. 
4. The model object constructor would convert that string[] to a Dictionary having a string as Key and List of list of strings as value(List<list<string>>). Get the line count by looking at the POEM key and iterate LineCount times to form a line. 
5. Recursive calling of a method EvaluateComponent() was used to evaluate each word we get from each list of string in the value part of the Dictionary. 

