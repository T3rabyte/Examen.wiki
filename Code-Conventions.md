## Code Naming Conventions
Naming conventions should be treated as law. A project that conforms to a naming convention is able to have its assets managed, searched, parsed, and maintained with incredible ease.


# Examples


| name           |   | convention                                                                                                                      |
|----------------|---|---------------------------------------------------------------------------------------------------------------------------------|
| class name     |   | should start with uppercase letter, be 1 noun with optional adjective and imply its purpose e.g. `Minigame`, `SingingFrogs` etc.|
| interface name |   | should start with uppercase letter and be an adjective e.g. `Runnable`, `Remote`, `ActionListener` etc.                         |
| method name    |   | should start with uppercase letter and be a verb e.g. `ActionPerformed()`, `Main()`, `Print()`, `Println()` etc.                |
| variable name  |   | should start with lowercase letter e.g. `firstName`, `orderNumber` etc.                                                         |
| constants name |   | should be in uppercase e.g. `RED`, `YELLOW`, `MAX_PRIORITY` etc.                                                                |                                              |   |   |












* Reveal intentions: `fileName` is better `f`; `maxPugs` is better than `pugs`.

* Make distinctions: `moneyInDollars` is better than `money`.

* Put the distinguishing aspect first: `dollarMoney` and `rupeeMoney` are better than `moneyInDollars` and `moneyInRupees`.

* Easy to pronounce: `timeStamp` is better than `ts`.

* Verbs for functions: `GetName()` and `IsPosted()` are good; `HasWeight()` or `IsMale()` when boolean values are returned; `ToDollars()` for conversions.

* One word, one concept: `fetch`, `retrieve`, `get all` imply the same thing: use one of them consistently.

* Relate to business context: `AddCustomer` is better than `IncrementCounter`.

* Use shortforms judiciously: `PremiumCust` may be used over `PremiumCustomer` to emphasize "Premium"; but `fn` is not a good substitute for `fileName`.

* Describe content and storage: `userInfoList` is better than `userInfo`.

* Plurals for containers: `fruitNames` is better than `fruit` for an array of fruit names.

* Describe content rather than presentational aspects: in CSS, for example, `main-section` is better than `middle-left-and-then-a-little-lower` as identifier name.

* Use Camel case: First letter of every word is lowercase (above convention still apply, so classes still start with a uppercase) with no spaces or symbols between words. Examples: `userAccount`, `fedEx`, `wordPerfect`.



## Scripting Templates
To save some time you can overwrite Unity's default script template with your own to automatically setup the namespace and regions etc. See this Unity article to learn how.

## Namespace 
To avoid conflicts with existing classes, enums, interfaces, and other elements from different namespaces or the global namespace, it is important to utilize namespaces. By using namespaces, you can ensure proper scoping and prevent clashes. It is recommended to name the namespace after your project to minimize conflicts with any imported third-party assets. Additionally, it is good practice to provide a summary for all public functions. Essentially, any function with a public access modifier should have its summary accurately documented.

## Variables
When it comes to naming variables, follow these conventions:

* Public variables should use PascalCase.
* Private variables should use _camelCase.
* Serialized private variables (using [SerializeField]) should use camelCase.
* UnityEvents should use PascalCase and start with "On".

## Class Organization

When structuring classes, it's crucial to prioritize the convenience of the reader over the writer. Since most readers will interact with the public interface of the class, it's recommended to have only one public type per source file, while allowing multiple internal classes. It is also best practice to name the source file after the public class it contains.

To maintain a clear and organized structure within namespaces, follow these guidelines:

Arrange class members in an alphabetical order, grouped into relevant sections:

* Constant Fields.
* Static Fields.
* Fields.
* Constructors.
* Properties.
* Events / Delegates.
* LifeCycle Methods (such as Awake, OnEnable, OnDisable, OnDestroy).
* Public Methods.
* Private Methods.
* Nested types.

Within each group, order the members based on their access level:

* Public.
* Serialized Fields.
* Internal.
* Protected.
* Private.

However, there is an exception to this order. Serialized or public UnityEvent should always be declared under everything else. This exception ensures a more organized appearance in the inspector.

By adhering to these practices, you can enhance the readability and maintainability of your code for anyone who interacts with it.