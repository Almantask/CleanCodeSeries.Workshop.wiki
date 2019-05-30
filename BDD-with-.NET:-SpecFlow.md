# Specflow Flow
1) Install SpecFlow extension to visual studio.


2) Create a test project and add the needed nugets:
1. SpecFlow
2. SpecFlow.Tools.MSBuild.Generation
3. SpecRun.SpecFlow
4. NUnit

![](images/SpecflowNugets.JPG)

3) Create new feature

![](images/FEature.JPG)

**Feature**- just a description of your tests. First half of key to BDD

**Scenario**- test steps-is the second half of key for BDD
* Given- setup input
* When- method call
* Then- assert

```
Feature: Greeter
	In order to do a demo
	I need to greet people first
	So that we avoid any rude reactions

@mytag
Scenario: Greet Person
	Given I have selected a language EN,
	When I greet a person with a name "Tom",
	Then the result should be "Hello, Tom!".
```


4) Generate template skeleton for your test

![](images/Defitions.JPG)

Inside the opened feature file, right click Generate Step Definitions. Select what you want and hit ok.


5) Fill the skeleton with your test implementation
```cs
[Binding]
    public class GreeterSteps
    {
        private string _result;
        private readonly Greeter _greeter = new Greeter();

        [Given(@"I have selected a language EN,")]
        public void GivenIHaveSelectedALanguageEN()
        {
            _greeter.Language = Language.EN;
        }
        
        [When(@"I greet a person with a name ""(.*)"",")]
        public void WhenIGreetAPersonWithAName(string p0)
        {
            _result = _greeter.Greet(p0);
        }
        
        [Then(@"the result should be ""(.*)""\.")]
        public void ThenTheResultShouldBe_(string p0)
        {
            Assert.Equal(_result, p0);
        }
    }
```

6) Rebuild test project


7) Run tests

8) Enjoy the results :)
![](images/Results.JPG)