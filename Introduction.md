# py-linq #

py-linq is a little wrapper package that I wrote a few years ago for querying and transforming collections of Python objects. I found that the built-in Python querying and transforming tools were lacking. Specifically, the Python API made the code unreadable and difficult to understand. It made me long for the LINQ API's available in .NET. So I decided to sit down and try to write it.

## Getting started ##

To get started using py-linq, you will need to install it from PyPI.

`pip install py-linq`

To start querying and transforming your Python collection you will need to import `Enumerable`.

`from py-linq import Enumerable`

### Enumerable ###

`Enumerable` is just the access point for the py-linq API. There are 2 ways to instantiate an `Enumerable` object.

<pre>
<code>my_collection = Enumerable()<br>
my_collection = Enumerable(<i>collection</i>)
</code></pre>

The _collection_ class has to implement the `__iter__` dunder. The default constructor `Enumerable()` is just `Enumerable(collection)` where _collection_ is `[]`. `Enumerable` itself is an iterable.

### LINQ methods ###

Once you have created an `Enumerable` instance, the LINQ methods will become available to you. The methods implemented at this point are:

1. [Select](https://github.com/viralogic/py-enumerable/wiki/Select)
