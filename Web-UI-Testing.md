# Web Testing
1) Add the following packages to your project: 

``Selenium.WebDriver``

Selenium.WebDriver.ChromeDriver (or other driver for the browser you use)

2) Test setup
```cs
public class SeleniumDriverFixture:IDisposable
    {
        public IWebDriver Driver { get; }
        public string homeUrl = $"http://localhost:{DummyAppTest.Port}";
        public string aboutPageUrl = $"http://localhost:{DummyAppTest.Port}/Home/Contact";

        public SeleniumDriverFixture()
        {
            var dir = Directory.GetCurrentDirectory();

            Driver = new ChromeDriver(dir) { Url = homeUrl };
        }

        public void Dispose()
        {
            Driver.Dispose();
        }

    }
```
3) Use case setup
```cs
public class DummyAppTest:IClassFixture<SeleniumDriverFixture>
    {
        private IWebDriver _driver;
        public const int Port = 52701;
        readonly string homeUrl = $"http://localhost:{Port}";
        readonly string aboutPageUrl = $"http://localhost:{Port}/Home/Contact";

        public DummyAppTest(SeleniumDriverFixture fixture)
        {
            _driver = fixture.Driver;
        }

        [Fact]
        public void MarkettingContact_Ok()
        {
            _driver.Url = aboutPageUrl;

            const string markettingRefXpath = @"/html/body/div[2]/address[2]/a[2]";
            var marketingField = _driver.FindElement(By.XPath(markettingRefXpath));
            Assert.NotNull(marketingField);
            Assert.Equal("Marketing@example.com", marketingField.Text);
        }

        [Fact]
        public void TestButtonAlertPops_TextEmpty_Ok()
        {
            _driver.Url = aboutPageUrl;
            var testButton = _driver.FindElement(By.Id("TestButton"));

            testButton.Click();
            var alertText = GetAlertText();

            Assert.True(string.IsNullOrEmpty(alertText));
        }

        [Fact]
        public async void TestButtonTestButtonClick_TextFilled_Ok()
        {
            _driver.Url = aboutPageUrl;

            var textBox = _driver.FindElement(By.Id("YourNameText"));
            const string name = "Almantas";
            await SimulateTyping(name, textBox, 500);

            var testButton = _driver.FindElement(By.Id("TestButton"));
            testButton.Click();

            var alertText = GetAlertText();
            textBox.Clear();
            Assert.Equal("Almantas", alertText);
        }

        private string GetAlertText()
        {
            var currentWindow = _driver.CurrentWindowHandle;
            var alert = _driver.SwitchTo().Alert();
            var text = alert.Text;
            alert.Accept();
            return text;
        }

        private async Task SimulateTyping(string word, IWebElement element, int waitTimeMs)
        {
            var sb = new StringBuilder();
            foreach (var letter in word)
            {
                await Task.Run(() => Thread.Sleep(waitTimeMs));
                element.Clear();
                sb.Append(letter);
                element.SendKeys(sb.ToString());
            }
        }
    }
```
P.S. Tor browser is also supported. All you need to do, is to target the firefox.exe (within tor browser installation directory) which listens on a specific port

# Recorded UI Tests
## Katalon Recorder
1) Get extension to your browser. For example Chrome: https://chrome.google.com/webstore/detail/katalon-recorder/ljdobmomdgdljniojadhoplhkpialdid
2) Open extension and record (that's really it :D)
3) If you want assert, you can right click on some element and choose one of the foolwing:

![](images/KatalonAssert.png)

4) Save the test suite as recorded suite or export to some of the more common languages (java, C#, python)..
