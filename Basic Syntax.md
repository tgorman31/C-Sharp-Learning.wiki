Below is an example C# program

```
using System;

namespace HelloWorld
{
  class Program
  {
    static void Main(string[] args)
    {
      Console.WriteLine("Hello World!");    
    }
  }
}
```

 - `using System` allows the use of classes from `System`

 - C# ignores blank lines

 - `namespace` is a container for classes and other namespaces

 - `{}` mark the beginning and end of a code block

 - `class` contains data and methods, and brings functionality to the program. All code that runs should be inside a class.

 - `Main` is another requirement and any code inside its curly braces will be executed

 - `Console` is a class of the `System` namespace and has the `WriteLine()` method which outputs the text within. If `System` was exculded, `Console.WriteLine()` would have to be prefixed with `System` i.e. `System.Console.WriteLine()`

 - Every C# statement should end in a semicolon `;`

 - C# is case sensitive therfore MyClass and myclass have 2 different meanings

 - The C# filename does not need to match the name of the class.
