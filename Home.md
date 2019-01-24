Welcome to the Java-Interview-Questions-And-Answers wiki!

# 001 - Can I add any object to HashMap as a key. 

Suppose object is employee

In order to be used as a HashMap as a key the class has to implement these two methods to reflect "equality" of two objects.

If you create two different instances with

employee a = new employee("xyz");

employee b = new employee("xyz");

and expect them to be equal and work in a HashMap, you have to override hashCode() so that it returns the same value in both instances, and equals() returns true when comparing them.

If the object identity is based on the string value, then
```
@Override
public int hashCode()
{
    return theStringValue.hashCode();
}
and
@Override
public boolean equals(Object o)
{
    return this.theStringValue.equals(o);
}
```
This should work

https://github.com/Jagannath-Mishra/Java-Interview-Questions-And-Answers/blob/master/Images/001.jpg?raw=true

![](https://github.com/Jagannath-Mishra/Java-Interview-Questions-And-Answers/blob/master/Images/001.jpg)
