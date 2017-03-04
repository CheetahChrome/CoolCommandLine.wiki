### Basic 

An operation is to be done if the sole data (with no option) received on the command line is a valid directory and to be able to validate and execute an operation if valid.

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