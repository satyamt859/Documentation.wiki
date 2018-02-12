What is NET Standard?

NET Standard is a specification for implementing the BCL. Since a .NET implementation is required to follow this standard, application developers will not have to worry about different versions of the BCL for each managed framework implementation


-------------------------------
In Visual Studio, there are at least 3 different types of class library you can create:

Class Library (.NET Framework)
Class Library (.NET Standard)
Class Library (.NET Core)


How to Implement the Repository Pattern in ASP.NET MVC Application................

The Repository Pattern is one of the most popular patterns to create an enterprise level application. It restricts us to work directly with the data in the application and creates new layers for database operations, business logic and the application’s UI. If an application does not follow the Repository Pattern, it may have the following problems:


TempData:


TempData in ASP.NET MVC can be used to store temporary data which can be used in the subsequent request. TempData will be cleared out after the completion of a subsequent request.

TempData is useful when you want to transfer non-sensitive data from one action method to another action method of the same or a different controller as well as redirects. It is dictionary type which is derived from TempDataDictionary.

You can add a key-value pair in TempData as shown in the below example.



`public class HomeController : Controller`
`{`
    `// GET: Student`
    `public HomeController()`
    `{`

    `}`
    `public ActionResult Index()`
    `{`
        `TempData["name"] = "Test data";`
        `TempData["age"] = 30;`

        `return View();`
    `}`

    `public ActionResult About()`
    `{`
        `string userName;`
        `int userAge;`
        
        `if(TempData.ContainsKey("name"))`
            `userName = TempData["name"].ToString();`
    
        `if(TempData.ContainsKey("age"))`
            `userAge = int.Parse(TempData["age"].ToString());`
    
        `// do something with userName or userAge here `

        `return View();`
    `}`
`}`



Points to Remember 👍 
TempData can be used to store data between two consecutive requests. TempData values will be retained during redirection.
TemData is a TempDataDictionary type.
TempData internaly use Session to store the data. So think of it as a short lived session.
TempData value must be type cast before use. Check for null values to avoid runtime error.
TempData can be used to store only one time messages like error messages, validation messages.
Call TempData.Keep() to keep all the values of TempData in a third request.




