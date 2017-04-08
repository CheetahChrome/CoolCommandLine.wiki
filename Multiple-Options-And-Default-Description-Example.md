While engineering this process I was actually using it and would like to show that real world example. The below code is example operations which just do a console out, but the options were real. The idea was that there were three independent options which the program would handle. But I ended up adding another solo option and here is the result. Obviously I understood what it could do, but someone new would need a description. 

I wanted to the description option to be as *turnkey* as possible and provide a true bare bones working description. The following is a unit test which I brought over to test the output of the description.

```
string info = "Operations to be performed: ";

CommandLineManager.Instantiation()
                  .DisplayBeforeDescription((o) => Console.WriteLine($"{info}{Environment.NewLine}"))
                  .DisplayProductAndVersion()
                  .DisplayDescriptionOnNoOperation()
                  .AddOption("Q", "Queue the App into named pipe remote command mode", clm => Console.WriteLine("Queue Mode"))
                  .AddOption("U", "Upload a file to Azure", clm => Console.WriteLine("Uploading"))
                  .AddValidation(clm => true)
                  .AssociateWithSubOptions("F", "C", "B")
                  .AddOptionRequiresData("F", "File name of the file.")
                  .AddOptionRequiresData("C", "(Azure) Container to use or create in Azure.")
                  .AddOptionRequiresData("B", "(Azure) Blob name to use. If none specified, the filename will be used.")
                  .AddOption("D", "Download a file From Azure", clm => Console.WriteLine("Downloading"))
                  .AddValidation(clm => true)
                  .AssociateWithSubOptions("F", "C", "B")
                  .AddOption("S", "Show credentials to be used",clm => Console.WriteLine("Showing"))
                  .Execute();
 ```

Now the Execute method above takes in a null to simulate no options received from the command line. The following is the description which prints out. 

```
TestCommandLine (1.0.0.0)

Operations to be performed: 

-U	Upload a file to Azure using
	-F { XXX } 	File name of the file.
	-C { XXX } 	(Azure) Container to use or create in Azure.
	-B { XXX } 	(Azure) Blob name to use. If none specified, the filename will be used.

-D	Download a file From Azure using
	-F { XXX } 	File name of the file.
	-C { XXX } 	(Azure) Container to use or create in Azure.
	-B { XXX } 	(Azure) Blob name to use. If none specified, the filename will be used.

-Q	Queue the App into named pipe remote command mode

-S	Show credentials to be used
```

 