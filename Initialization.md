There a two ways to initialize. Keep in mind that there is no overloaded constructors to pass in arguments during instantiation.

### Standard

    var clm = new CommandLineManager();
    ...
    clm.Execute( ... );

Also one can start it without assigning it to a local variable and then can *chain* the commands as such:
    
    (new CommandLineManager()).AddOption( ... )
                              ...
                              .Execute( ... )
                               

### Static

Static initialization can occur and allow for optional chaining as well.

     CommandLineManager.Instantiation()
                       .AddOption( ... )
                       .Execute( ... )