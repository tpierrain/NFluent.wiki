# Welcome to the NFluent wiki!
Those pages are dedicated to the documentation of NFluent!

You can also check [NFluent web site](http://www.n-fluent.net/) for general information and presentation material.
This documentation reflects the latest available version.

Each check comes with some code sample for a successful check and a failing one.
Note this is not a classical API documentation, with method signature and parameters list; such a format is not suited to NFluent due to the massive usage of extension methods and hidden helper types.

Happy reading. Enjoy, and check your code!

**Refer To V3.0 (beta)**

## How to contact the team?
### 1. Questions
You can read this wiki to discover available checks and what you can do with them, as well as more advanced features that permit fine control of NFluent behaviour.
If you need help, advice or want to make some remarks, you can reach for us through [Gitter](https://gitter.im/nfluent/community]).
You can also contact the official NFluent Twitter account [@NFluent](https://twitter.com/Nfluent).
You can ask anything related to NFluent (from how to install it to whatever complex check you need to achieve), we will our best to help you.

### 2. Issues, feature requests and contributions
Use GitHub issue pages to for those. False negatives (i.e. tests that succeed while they should have failed) are handled as urgent issue, are typically solved and released within a few days.
This (free) post (on medium) is a good guide on how to create an issued: [Opening an Issue (in GitHub)](https://medium.com/@Cyrdup/opening-an-issue-in-github-faceb934283d?source=friends_link&sk=64819211f5630dd40bcbb419a486dd37).

### 3. Joining the core team.
Candidates are welcome.
If you are interested in joining a strong open source project and want to help make a difference in development and testing practices, you can reach for us through previous listed channel. We will give you access to the project slack.
Contributions can take many forms, it can be code, but articles, documentations and even (fact grounded) opinions are helpful.

## Entries:
* [Welcome](./)
  * [Changelog](Changelog)
  * [WIP/Beta](WIP)
  * [Versioning Policy](Versioning)
* [How to start](Welcome-to-the-NFluent-wiki)
  * [Working with NFluent](working-with-NFluent)
  * [Check entry points](NFluent's-assertions-structure)
  * [Most used checks](NFluent-bestof)
  * [Chaining checks](chaining-checks)
  * [Customising NFluent behaviour](Configuring-NFluent)
* [Customising error messages](custom-messages)
* [Check.That](Check.That)
  * [All](All-types) ([Equality](All-types#equality-related-checks), [Type](All-types#type-related-checks))
  * [Reference types](Reference-types)
  * [Members based](Member-based)
  * [IEnumerable](enumerable-types) ([Properties](Enumerable-types#checks-on-properties), [Content](Enumerable-types#checks-on-content), [Elements](Enumerable-types#checks-on-element))
  * [String](strings) ([Properties](Strings#checks-on-properties), [Content](Strings#checks-on-content), [RegExp](Strings#regular-expression-checks) )
  * [Numeric Type](Numeric-types)([Properties](Numeric-types#properties), [Comparisons](Numeric-types#comparison-checks), [Floating](Numeric-types#floating-checks))
  * [Dictionary](Dictionaries)
  * [Char](Characters) ([Properties](Characters#properties), [Value](Characters#Value))
  * [IComparable](IComparable)
  * [DateTime](DateTime-checks)
  * [DateTimeOffset](DateTimeOffset-checks)
  * [Misc](Misc-checks): [Boolean](Misc-checks#boolean), [TimeSpan](Misc-Checks#timespan), [Stream](Misc-Checks#stream), [Enum](Misc-checks#enum), [EventWaitHandle](Misc-checks#eventwaithandle)
* [Check.ThatCode](Check.ThatCode)
  * [Exceptions](Check.ThatCode#exceptions)
  * [Extensions](Check.ThatCode##extensions-to-exception-checks)
  * [Performance](Check.ThatCode#performance)
* [Check.ThatDynamic](Check.ThatDynamic)
* [Extensibility](Extensibility)
  * [Advanced Checks](advanced-checks)
* [Auxiliary types](types) ([TimeUnit](types#timeunit))
* [Mocks](Mocks)
* [Versioning Policy](Versioning)
* [Changelog](Changelog)
* [WIP/Beta](WIP)
* [Misc. links](Misc)

NFluent is now listed on [**Awesome.net**](https://dotnet.libhunt.com/project/nfluent). Show some NFluent's love and post your testimony!