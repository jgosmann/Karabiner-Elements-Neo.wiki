# Setup the code signing identity

1. Install Xcode from the App Store.
2. Open the Xcode preferences, go to the “eAccounts” tab and select your Apple ID.
3. In the lower right corner should be a “View Details…” button. Click it.
4. Click the “Create” buttons next to “Developer ID Application” and “Developer ID Installer”
5. Open “Keychain Access” and search for “Mac Developer: <your email>”. Select it and click the little “i” at the bottom of the window.
6. In the info window scroll all the way down to “Fingerprints” and copy the value next to “SHA1”. We will need it in a moment.

# Build

1. Open a Terminal.
2. Clone Karabiner-Elements-Neo: `git clone https://github.com/jgosmann/Karabiner-Elements-Neo.git`.
3. `cd Karabiner-Elements-Neo`
4. Edit `codesign-pkg.sh` and `codesign.sh` in the `Karabiner-Elements-Neo/scripts` folder. In both files change line three to `CODESIGN_IDENTITY='<your SHA1>'` where `<your SHA1>` is the SHA1 value you copied above without spaces.
4. Build: `make`. At some point you will get asked multiple times to allow “codesign” access to your keychain. Click “Allow” for all of them.

This should leave a file `Karabiner-Elements-<version>-neo.dmg` in the `Karabiner-Elements-Neo` folder that can be installed as usual. If you already have a Karabiner-Elements version installed, uninstall it first and reboot your Mac before installing another version. After the installation it might be necessary to open Karabiner-Elements once to have it work.