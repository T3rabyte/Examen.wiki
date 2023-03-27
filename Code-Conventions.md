| name           |   | convention                                                                                                                      |
|----------------|---|---------------------------------------------------------------------------------------------------------------------------------|
| class name     |   | should start with uppercase letter, be 1 noun with optional adjective and imply its purpose e.g. `Minigame`, `SingingFrogs` etc.|
| interface name |   | should start with uppercase letter and be an adjective e.g. `Runnable`, `Remote`, `ActionListener` etc.                         |
| method name    |   | should start with uppercase letter and be a verb e.g. `ActionPerformed()`, `Main()`, `Print()`, `Println()` etc.                |
| variable name  |   | should start with lowercase letter e.g. `firstName`, `orderNumber` etc.                                                         |
| package name   |   | should be in lowercase e.g. `java`, `lang`, `sql`, `util` etc.                                                                  |
| constants name |   | should be in uppercase e.g. `RED`, `YELLOW`, `MAX_PRIORITY` etc.                                                                |                                              |   |   |












* Reveal intentions: `fileName` is better `f`; `maxPugs` is better than `pugs`.

* Make distinctions: `moneyInDollars` is better than `money`.

* Put the distinguishing aspect first: `dollarMoney` and `rupeeMoney` are better than `moneyInDollars` and `moneyInRupees`.

* Easy to pronounce: `timeStamp` is better than `ts`.

* Verbs for functions: `GetName()` and `IsPosted()` are good; `HasWeight()` or `IsMale()` when boolean values are returned; `ToDollars()` for conversions.

* One word, one concept: `fetch`, `retrieve`, `get all` imply the same thing: use one of them consistently.

* Relate to business context: `AddCustomer` is better than `IncrementCounter`.

* Use shortforms judiciously: `PremiumCust` may be used over `PremiumCustomer` to emphasize "Premium"; but `fn` is not a good substitute for `fileName`.

* Describe content rather than storage: `user_info` is better than `user_list`.

* Plurals for containers: `fruitNames` is better than `fruit` for an array of fruit names.

* Describe content rather than presentational aspects: in CSS, for example, `main-section` is better than `middle-left-and-then-a-little-lower` as identifier name.

* Use Camel case: First letter of every word is capitalized with no spaces or symbols between words. Examples: `UserAccount`, `FedEx`, `WordPerfect`. A variation common in programming is to start with a lower case: `iPad`, `eBay`, `fileName`, `userAccount`. Microsoft uses the term Camel Case to refer strictly to this variation.