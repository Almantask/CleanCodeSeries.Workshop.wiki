# UI Testing

## Web Testing
1) Add the following packages to your project: 

Selenium.WebDriver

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
## Desktop Testing
1) Download [desktop actions recorder](https://github.com/Microsoft/WinAppDriver/releases/download/v1.1/WindowsApplicationDriver.msi)
2) Run WinAppDriver.exe. If nothing happens, you got an error. The most likely cause of that is that you need to enable developer settings. If it's running, skip to step 5. If it works you should see the following:

https://docs.microsoft.com/en-us/windows/uwp/get-started/enable-your-device-for-development

3) Go to windows settings and open the for developers sections. Mark the developer mode.

https://cdn1.imggmi.com/uploads/2019/4/30/5caa1dc7d57cc83c59ea432ddb594735-full.png

4) If it's still not working, try running WinAppDriver.exe from cmd. You will at least be able to see the exact error as the console window will not terminate immediatly.
5) Do a test setup
In my case it was a custom winforms application- calculator. I was using xUnit.
```cs
    public class ApiumDriverFixture : IDisposable
    {
        // Note: append /wd/hub to the URL if you're directing the test at Appium
        private const string WindowsApplicationDriverUrl = "http://127.0.0.1:4723";
        private const string pathToAppUnderTest = @"C:\CleanCodeSeries.Workshop\src\CleanCodeSeries.Workshop.Lesson8.DummyApp.Desktop\CleanCodeSeries.Workshop.Lesson8.DummyApp.Desk\bin\Debug\CleanCodeSeries.Workshop.Lesson8.DummyApp.Desk.exe";
        public WindowsDriver<WindowsElement> Driver;

        public ApiumDriverFixture()
        {
            LaunchAppAndListen();
        }

        private void LaunchAppAndListen()
        {
            DesiredCapabilities appCapabilities = new DesiredCapabilities();
            appCapabilities.SetCapability("app", pathToAppUnderTest);
            Driver = new WindowsDriver<WindowsElement>(new Uri(WindowsApplicationDriverUrl), appCapabilities);
        }

        public void Dispose()
        {
            Driver.Dispose();
        }
    }
```

6) Setup test case
```cs
// Finds element by text rendered.
            _driver.FindElementByName("1").Click();
            _driver.FindElementByName("+").Click();
            _driver.FindElementByName("2").Click();
            _driver.FindElementByName("=").Click();

            // Finds element by control id.
            var result = _driver.FindElementByAccessibilityId("TextBoxResult");

            Assert.Equal("3", result.Text);

            _driver.FindElementByName("C").Click();
            Assert.Equal("", result.Text);
```
7) Work with it!

Extra: it makes your life easier if you know what you need to select. There exists a similar browser-like selector for desktop applications. You will need [Windows SDK](https://developer.microsoft.com/en-us/windows/downloads/windows-10-sdk) for it. The inspector folder can be found in the following directory: C:\Program Files (x86)\Windows Kits\10\bin\10.0.18362.0\x64
Try checking multiple version, because it is usually in the newest version (in my case 10.0.18362.0 has it, but not 10.0.16299.0)
https://cdn1.imggmi.com/uploads/2019/4/30/5b8a9bc36007b590c514ac9b3dc23055-full.png

## Recorded Web UI Tests
### Katalon Recorder
1) Get extension to your browser. For example Chrome: https://chrome.google.com/webstore/detail/katalon-recorder/ljdobmomdgdljniojadhoplhkpialdid
2) Open extension and record (that's really it :D)
3) If you want assert, you can right click on some element and choose one of the foolwing:
https://cdn1.imggmi.com/uploads/2019/5/2/54cc04eb17f11cda7d0cf7b4e4298ae8-full.png
4) Save the test suite as recorded suite or export to some of the more common languages (java, C#, python)..
