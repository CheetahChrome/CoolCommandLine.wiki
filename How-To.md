### Basic 

A single operation is to be done that does not require data. No title or description will be provided if '-L' is not supplied.

```C#
#using CoolCommandLine;
    
static void Main(string[] args)
{
  // Look for the "-L" on the command line and if found simulate an action by writing the event out to the console. 
  CommandLineManager.Instantiation()
                    .AddOption("L, List", "List the data.", (clm)=> Console.WriteLine($"Listing operation returned {clm.L} "))
                    .Execute(args);
}
```

### Basic With Titles and Descriptions

```
  // Look for the "-L" on the command line with data and if found simulate an action by writing the event out to the console. 
  CommandLineManager.Instantiation()
                    .AddOptionRequiresData("L, List", "List the data.", (clm)=> Console.WriteLine($"Listing operation returned {clm.L} "))
                    .Execute(args);
```
