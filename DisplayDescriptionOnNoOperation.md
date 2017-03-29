CoolCommandLine manager provides an automatic way to display a message about the options your command line operations have. By calling `DisplayDescriptionOnNoOperation` will tell the manager to display the information provided about the options during setup. 

Each option will be listed in order that they were added with the descriptive text provided. Options which require data will have an { XXX } after their letter listing but before the description.

This text will only show up when no operation has occurred.

If one needs to override the default descriptive method then pass in an `Action` to be used instead. `(Action<CommandLineManager> alternateDescription = null)`.

## Example
```
 CommandLineManager.Instantiation()
                   .DisplayTitleAndVersion()
                   .DisplayDescriptionOnNoOperation()
                   .AddOption("M", "Migrate the directory")
                   .AddOptionRequiresData("D", "Directory To Migrate")
                   .Execute();
```