# Build Instructions for Visual Studio 2026

This document contains instructions to build xlOil with Visual Studio 2026.

## MSVC v143 Build Tools

The xlOil solution is currently configured for MSVC v143 build tools (Visual Studio 2022).

MSVC v143 build tools need to be installed separately via Visual Studio Installer.

<img width="681" height="267" alt="msvc_v143_buildtools" src="https://github.com/user-attachments/assets/0530af6c-927c-40a5-82fa-9013c0b59cf7" />

As per [this post](https://stackoverflow.com/questions/72573273/the-build-tools-for-v143-cannot-be-found-build-tool-installed-using-correct), the installation needs to be done via the `Individual components` tab. The installation via the checkbox under `Installation details` does not work.

## Active Template Library (ATL) Header

The xlOil solution requires [ATL headers](https://learn.microsoft.com/en-us/cpp/mfc/mfc-and-atl?view=msvc-170).

ATL headers are optional components which also need to be installed for the MSVC v143 build tools.

<img width="649" height="318" alt="msvc_v143_atl_headers" src="https://github.com/user-attachments/assets/ffc41970-76bd-4c81-8f95-175c1a481ddd" />

## Build xlOil Solution

The xlOil solution is build from the command line via setting environment variables and invoking the build tools.

Note that paths to Visual Studio changed compared to earlier versions.

Environment variables are set via `vsdevcmd.bat`.

```
call "C:\Program Files\Microsoft Visual Studio\18\Community\Common7\Tools\vsdevcmd.bat"

```

The solution is build as follows.

```
msbuild xlOil.sln /p:Configuration=Release /p:Platform=x64
```

The xlOil Excel add-in `xlOil.xll` and additional artifacts are generated in the folder

```
C:\...\xloil\build\x64\Release
```

The relevant artifacts are

| File                  | Description
|-----------------------|--------------
| `xlOil.xll`           | Excel add-in
| `xlOil.ini`           | xlOil configuration file
| `xlOil.dll`           | additional shared library
| `xlOil_Python.dll`    | additional shared library
| `xlOil_Python314.pyd` | additional shared library
| `xlOil_SQL.dll`       | additional shared library
| `xlOil_Utils.dll`     | additional shared library
