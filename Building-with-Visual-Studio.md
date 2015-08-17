## Building LibSass with Visual Studio

### Requirements:

The minimum requirement to build LibSass with Visual Studio is "Visual Studio 2013 Express for Desktop". 

It is recommended to have `git` install and available in `PATH`, so to deduce the `libsass` version information. For instance, if GitHub for Windows (https://windows.github.com/) is installed, the `PATH` will have an entry resembling: `X:\Users\<YOUR_NAME>\AppData\Local\GitHub\PortableGit_<SOME_GUID>\cmd\` (where `X` is the drive letter of your System Drive). If `git` is not available, inquiring the LibSass version will result in `[NA]`.

### Build Steps:

#### From Visual Studio:

On opening the `win\libsass.sln` solution and build (Ctrl+Shift+B) to build `libsass.dll`.

To Build libsass as a static Library, it is recommended to set an environment variable `LIBSASS_STATIC_LIB` before launching the project:

```cmd
cd path\to\libsass
SET LIBSASS_STATIC_LIB=1
::
:: or in PowerShell:
:: $env:LIBSASS_STATIC_LIB=1
::
win\libsass.sln
```

Visual Studio will form the filtered source tree as shown below:

![image](https://cloud.githubusercontent.com/assets/3840695/9298985/aae9e072-44bf-11e5-89eb-e7995c098085.png)

`Header Files` contains the .h and .hpp files, while `Source Files` covers `.c` and `.cpp`. The other used headers/sources will appear under `External Dependencies`. 

If there is a libsass code file appearing under External Dependencies, it can be changed by altering the `win\libsass.vcxproj.filters` file or dragging in Solution Explorer. 

#### From Command Prompt:

Note in the following commands:

`X`: System Drive
`12.0`: Visual Studio 2013's MSBuild, for VS2015 replace `12.0` with `14.0`

Open a command prompt:

To build dynamic/shared library (`libsass.dll`):

```cmd
SET LIBSASS_STATIC_LIB=
"X:\Program Files (x86)\MSBuild\12.0\Bin\MSBuild" path\to\libsass\win\libsass.sln
:: where X is the system drive.
```

To build static library (`libsass.lib`):

```powershell
SET LIBSASS_STATIC_LIB=1
"X:\Program Files (x86)\MSBuild\12.0\Bin\MSBuild" path\to\libsass\win\libsass.sln
:: where X is the system drive.
```

#### From PowerShell:

To build dynamic/shared library (`libsass.dll`):

```powershell
$env:LIBSASS_STATIC_LIB=$null
&"X:\Program Files (x86)\MSBuild\12.0\Bin\MSBuild" path\to\libsass\win\libsass.sln
# where X is the system drive.
```

To build static library (`libsass.lib`):

```powershell
$env:LIBSASS_STATIC_LIB=1
&"X:\Program Files (x86)\MSBuild\12.0\Bin\MSBuild" path\to\libsass\win\libsass.sln
# where X is the system drive.
```

### Get the source
```bash
# using git is preferred
git clone https://github.com/sass/libsass.git
git clone https://github.com/sass/sassc.git libsass/sassc
# only needed if you want to run the testsuite
git clone https://github.com/sass/sass-spec.git libsass/sass-spec
```

### Compile sassc

Sometimes `msbuild` seems not available from the command prompt. Just search for it and add it to the global path. It seems to be included in the .net folders too. 

```bat
cd libsass
REM set PATH=%PATH%;%PROGRAMFILES%\MSBuild\12.0\Bin
msbuild /m:4 /p:Configuration=Release win\libsass.sln
REM running the spec test-suite manually (needs ruby and minitest gem)
ruby sass-spec\sass-spec.rb -c win\bin\sassc.exe -s --ignore-todo sass-spec/spec
cd ..
```

[1]: http://sourceforge.net/projects/mingw/files/latest/download?source=files
[2]: https://msysgit.github.io/
[3]: http://rubyinstaller.org/