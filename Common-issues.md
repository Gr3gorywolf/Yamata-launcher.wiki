
### [LINUX] The app got installed and it opens up and the it suddenly crashes

Sometimes on distros like cachyOs that are bare distros, you may get a error like this:
```
[1]    66666 segmentation fault (core dumped)  ./yamata-launcher-x86.AppImage

```
this is beacause on some distros there's folders that are restricted where the AppImage alocate things temporally, in order to solve this issue you should run the app that its located on ```~/Applications/yamata-launcher-x86.AppImage``` and run with ```sudo```

### [LINUX] The app is not allowing me to create site cookies

The app uses a secure storage for saving the site cookies wich depends on libsecret, libsecret uses either kwallet or gnome-keyring or any equivalent to access to that storage, if not installed you will receive a error as a result, just make sure to have a keyring manager installed in order to work with cookies