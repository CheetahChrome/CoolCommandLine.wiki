`DisplayProductAndVersion(string product = "", string afterVersion = "")` gets the calling assembly and reflects the product and version to display whenever the program runs. The output when called with no passed in arguments for a version 1 of "MyProgram" would like this:

> MyProgram (1.0.0.0)

Note the product reflection can be overridden by passing in a value in the `product` variable. Keep in mind that a space should be added, such as `"NewProduct "` to give a space to the version to be printed out. 

`afterVersion` is text to be added after the version instead of a `)`.

Note if one wants to fully provide a title to the application, it should be added in the [[PreExecuteAction|PreExecuteAction]] operation.

#### See Also
* [[DisplayTitleAndVersion|DisplayTitletAndVersion]]
* [[PreExecuteAction|PreExecuteAction]]