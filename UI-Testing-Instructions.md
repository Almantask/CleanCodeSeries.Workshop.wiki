# UI Testing

## Web Testing


## Desktop Testing
### Instructions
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
7) Work with it!

Extra: it makes your life easier if you know what you need to select. There exists a similar browser-like selector for desktop applications. You will need [Windows SDK](https://developer.microsoft.com/en-us/windows/downloads/windows-10-sdk) for it.
