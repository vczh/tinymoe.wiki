Before you write a real world Tinymoe program, you should know how Tinymoe processes data.

There are 3 kinds of data
* Literals
* Symbols
* Objects

####Literals
Literals are constant numbers and strings. 1 is a literal of integer. 1.2 is a literal of float. "Text" is a literal of string.

####Symbols
Symbols are constants using a name. Like true and false is a symbol of boolean, and null represents nothing for any value of type. You can define your own symbol, but you cannot give them a type. For example:
```
module Seasons
using standard library

symbol spring
symbol summer
symbol autumn
symbol winter

sentence print (message)
	redirect to "Print"
end

phrase main
	print "My favorite season is " & summer & "!"
end
```
This program will print "My favorite season is summer!".

You can compare symbols using = and <> for equality. For example:
```
module Seasons
using standard library

symbol spring
symbol summer
symbol autumn
symbol winter

phrase (a) and (b) are the same season
	set the result to a = b
end

phrase main
	if spring and summer are the same season
		print "The world is mad!"
	end
end
```
This programm will print nothing, because (spring = summer) is false.

####Objects