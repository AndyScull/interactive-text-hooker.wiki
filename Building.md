Basic instructions are [here](https://github.com/AndyScull/interactive-text-hooker/blob/master/Build.txt), but I submit some further details.

Install:

- [Visual Studio 2010 Express](https://msdn.microsoft.com/en-us/subscriptions/hh442898.aspx#searchTerm=Visual%20Studio%202010%20Express&ProductFamilyId=0&Languages=en&PageSize=10&PageIndex=0&FileId=0)
  - You only need the C++ mode
- [Windows Driver Kit 7.1 (7600.16385.1)](https://msdn.microsoft.com/en-us/subscriptions/hh442898.aspx#searchTerm=windows%20driver%20kit&ProductFamilyId=0&Languages=en&PageSize=10&PageIndex=0&FileId=0)
  - The installer will ask which features you want to install. I specified "Build Environments", "Tools" and "Debugging Tools for Windows", since I wasn't sure which one contains `ntdll.lib` and `winres.h`

In the root of the solution, create a folder `interactive-text-hooker\lib\Debug` and `interactive-text-hooker\Release`

Copy `C:\WinDDK\7600.16385.1\lib\win7\i386\ntdll.lib` into `interactive-text-hooker\lib\Debug` and also into `interactive-text-hooker\lib\Release`.

Copy `C:\WinDDK\7600.16385.1\inc\api\winres.h` into `interactive-text-hooker\ITH`

===

I recommend releasing some built binaries on your [releases page](https://github.com/AndyScull/interactive-text-hooker/releases). I can provide these if you do not have any conveniently available.

===

Fun fact: `winres.h` is [already in the source tree](https://github.com/AndyScull/interactive-text-hooker/blob/master/include/winres.h), but in the wrong place (it needs to be in `interactive-text-hooker\ITH` instead). Yes, this is the same file as the `C:\WinDDK\7600.16385.1\inc\api\winres.h` that you can acquire from Windows Driver Kit 7.1 7600.16385.1.