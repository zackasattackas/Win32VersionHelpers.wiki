Welcome to the Win32VersionHelpers wiki!

## Helper Functions

The Win32 API contains a set of helper functions to test if the current Windows version is greater than or equal to a specific version. Because these are functions are actually macros, P/Invoking them is not possible. In order to mimic the functionality, the VerifyVersionInfo function is called, which is actually just what the macros themselves do.

For more information on these functions, see the [MSDN](https://msdn.microsoft.com/en-us/library/windows/desktop/dn424972(v=vs.85).aspx) documentation.

### Examples
Test the current windows version using a helper function.
```C#
static void Main() {
    var isWin7 = VersionHelpers.IsWindows7OrGreater();
    Console.WriteLine($"Is Win7 or higher? {isWin7}");
}
```
Test if OS is Windows Server:
```C#
static void Main() {
    Console.WriteLine($"Is Windows Server? {VersionHelpers.IsWindowsServer()}");
}
```
Test the current Windows version using specific values:
```C#
static void Main() {
    var osvi = new OsVersionInfo
        {
            MajorVersion = 10,
            ProductType = OsProductTypes.Server
        }
        .AddCondition(VersionInfoParts.MajorVersion, Conditions.EqualTo)
        .AddCondition(VersionInfoParts.ProductType, Conditions.EqualTo);

    Console.WriteLine($"Is Server 2016? {VersionHelpers.VerifyVersionInfo(osvi)}");
}
```

## OsVersionInfo

The GetVersionEx function populates the members of an OSVERSIONINFOEX struct with various details about the operating system version. The VersionHelpers.GetOsVersionInfo() method and OsVersionInfo type wrap these entities respectfully.

### Examples

Get the current OS version info:
```C#
static void Main() {
    var osvi = VersionHelpers.GetOsVersionInfo();
    const string fmt = "{0,-16} : {1}";
    Console.WriteLine(fmt, nameof(osvi.MajorVersion), osvi.MajorVersion);
    Console.WriteLine(fmt, nameof(osvi.MinorVersion), osvi.MinorVersion);
    Console.WriteLine(fmt, nameof(osvi.BuildNumber), osvi.BuildNumber);
    Console.WriteLine(fmt, nameof(osvi.Platform), osvi.Platform);
    Console.WriteLine(fmt, nameof(osvi.CsdVersion), osvi.CsdVersion);
    Console.WriteLine(fmt, nameof(osvi.ServicePackMajor), osvi.ServicePackMinor);
    Console.WriteLine(fmt, nameof(osvi.ServicePackMinor), osvi.ServicePackMinor);
    Console.WriteLine(fmt, nameof(osvi.AvailableSuites), osvi.AvailableSuites);
    Console.WriteLine(fmt, nameof(osvi.ProductType), osvi.ProductType);
}
```