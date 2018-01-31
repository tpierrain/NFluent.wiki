# Welcome to the NFluent wiki

Those pages are dedicated to the documentation of NFluent!

You can also check [NFluent web site](http://www.n-fluent.net/) for general information and presentation material.

### What is NFluent?
NFluent is an assertion library. It helps developers write and maintain their automated unit tests.
### What are the prerequisites?
* Understanding unit testing/TDD/BDD (you can try [NUnit website](http://nunit.org/)  if you want to know more on those topics)
* Simply add NFluent to your test project(s) with Nuget (search for NFluent)
* Nothing else. NFluent is compatible with all testing frameworks (NUnit, xUnit, MSTest,...)
### Writing your first test.
We will use a calculator as our reference project.
Using NUnit, your test will look like:
`[Test]
public void CalculatorShouldAddCorrectly()
{
  $var myCalculator = new Calculator();
  Check.That(myCalculator.Add(2,5).IsEqualTo(7);
  // NUnit equivalent Assert.AreEqual(7, myCalculator.Add(2,5)
}`


