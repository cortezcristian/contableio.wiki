```
> npm install -g electron-rebuild@1.3.0
> electron-rebuild .
Unable to find electron-prebuilt's version number, either install it or specify an explicit version
> npm install electron-rebuild@1.3.0 --msvs_version=2015 --save
> # After installing visual studio comminity 2015 it works
>  .\node_modules\.bin\electron-rebuild -w sqlite3 -p --msvs_version=2015
```


<img src="https://www.dropbox.com/s/im6g7mtq0nnxaml/Screenshot%202016-11-02%2013.54.17.png?dl=1" width="600" />

```
> set VCTargetsPath=C:\Program Files (x86)\MSBuild\Microsoft.Cpp\v4.0\V140\
> electron-packager . --out=dist --asar --overwrite --platform=win32
> npm install -g node-gyp
> # copy the db folder into dist\Contableio-win32-x64
```

## Articles Development

- [windows-build-tools not installing Windows SDK 8.1](https://github.com/felixrieseberg/windows-build-tools/issues/9)
- [Windows users are not happy.](https://github.com/nodejs/node-gyp/issues/629#issuecomment-153196245)
- [Download Visual C++ Build Tools](http://landinghub.visualstudio.com/visual-cpp-build-tools)
- [Visual C++ Tools for Windows 10 Technical Preview](https://blogs.msdn.microsoft.com/vcblog/2015/03/26/visual-c-tools-for-windows-10-technical-preview/)
- [VisualStudioUninstaller](https://github.com/Microsoft/VisualStudioUninstaller/releases)
- [Unable to find electron-prebuilt's version number](https://github.com/electron/electron-rebuild/issues/35)
- [Can't rebuild nslog on windows](https://github.com/electron/electron-rebuild/issues/15)

## Articles Build
- ["Uncaught Error: Cannot find module" after packaging for win32](https://github.com/electron-userland/electron-packager/issues/217)
- [Package electron-installer-windows](https://www.npmjs.com/package/electron-installer-windows)

## To try

- mousetraps solution 

https://github.com/nodejs/node-gyp/issues/629#issuecomment-153196245

- pablorsk solution

```
npm install --global --production windows-build-tools
```

- Ciantic solution


https://github.com/EmergingTechnologyAdvisors/node-serialport/issues/538#issuecomment-252436459


https://github.com/nodejs/node-gyp/issues/307#issuecomment-240556824

<img src="https://www.dropbox.com/s/uvomhx6s940djai/Screenshot%202016-11-02%2013.34.00.png?dl=1" width="600" />