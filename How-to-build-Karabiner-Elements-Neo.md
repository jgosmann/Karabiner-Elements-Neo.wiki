# Requirements

1. Xcode, can be installed from within the App Store.
2. Command line developer tools, can be installed from within Xcode or by running the following command in a terminal: `xcode-select --install`.
3. [Boost 1.61.0+ (header-only)](http://www.boost.org/), I installed mine by installing [MacPorts](https://www.macports.org/install.php) and running `sudo port install boost` in a terminal (equivalently, [Homebrew](http://brew.sh/) has `brew install boost`).

# Setup the code signing identity

<!--
Q: Please clarify: Is this needed? Do you need to be a (paid) macOS developer member? I was not able to do this with my personal account (create “Developer ID Application” and “Developer ID Installer”), also not with my company (iOS) account.
A: No, you can create a “Mac Development” signing identity free of charge.
-->

1. Open the Xcode preferences, go to the “Accounts” tab and select your Apple ID.
2. In the lower right corner should be a “View Details…” button. Click it.
3. Click the “Create” buttons next to “Mac Development”.
4. Open “Keychain Access” and search for “Mac Developer: <your email>”. Select it and click the little “i” at the bottom of the window.
5. In the info window scroll all the way down to “Fingerprints” and copy the value next to “SHA1”. We will need it in a moment.

# Build

1. Open a Terminal.
2. Clone Karabiner-Elements-Neo: `git clone https://github.com/jgosmann/Karabiner-Elements-Neo.git`.
3. `cd Karabiner-Elements-Neo`
4. Edit `codesign-pkg.sh` and `codesign.sh` in the `Karabiner-Elements-Neo/scripts` folder. In both files change line three to `CODESIGN_IDENTITY='<your SHA1>'` where `<your SHA1>` is the SHA1 value you copied above without spaces.
4. Build: `make`. At some point you will get asked multiple times to allow “codesign” access to your keychain. Click “Allow” for all of them.

This should leave a file `Karabiner-Elements-<version>-neo.dmg` in the `Karabiner-Elements-Neo` folder that can be installed as usual. If you already have a Karabiner-Elements version installed, uninstall it first and reboot your Mac before installing another version. After the installation it might be necessary to open Karabiner-Elements once to have it work.