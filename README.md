# The App of Aldrin
Mobile Companion application for the DnD Compass device

## Setup

Make sure to get the following version on your environment:
| Package | Version |
| ------- | ------- |
| nodeJS  |  25.4.0 |
| npm     |  11.7.0 |
| OpenJDK | 21.0.10 |

Run the following command to get the environment setup done:

```bash
command -v npm2 &> /dev/null || brew install node
npm install -g @ionic/cli
```

Also, in order to get the app running on a local Android device, you'll need to install Android Device Bridge
```bash
brew install openjdk@21
sudo ln -sfn /opt/homebrew/opt/openjdk/libexec/openjdk.jdk /Library/Java/JavaVirtualMachines/openjdk.jdk
sudo ln -sfn /opt/homebrew/opt/openjdk@21/libexec/openjdk.jdk /Library/Java/JavaVirtualMachines/openjdk-21.jdk
brew install --cask android-platform-tools
```

And you'll need the Android SDK. The simplest way is to just install [Android Studio](https://developer.android.com/studio). But if you just want the SDK, find in the download page the "**Command-line tools only**" section and get the zip file.

Then, move to the download folder and execute the following commands:
```bash
cd ~/Downloads
mkdir android_sdk & cd android_sdk
mv ../commandlinetools-mac-<XYZ>_latest.zip cmd-tools.zip # Replace <XYZ> with the current build version you downloaded
unzip cmd-tools.zip
mkdir -p ~/Library/Android/sdk/cmdline-tools/latest
mv cmdline-tools/* ~/Library/Android/sdk/cmdline-tools/latest/
echo 'export ANDROID_HOME=$HOME/Library/Android/sdk' >> ~/.zshrc
echo 'export PATH=$PATH:$ANDROID_HOME/cmdline-tools/latest/bin:$ANDROID_HOME/platform-tools' >> ~/.zshrc
soruce ~/.zshrc
sdkmanager "platform-tools"
```

Now, set your Android device into `Developer Mode`, and enable USB debugging. Connect it to your machine, it'll ask you if you want to allow USB debugging, say yes.

To check if all this worked, you can run these commands:
```bash
$ adb devices
List of devices attached
5d52cadf0505    device

$ ionic cap run android --list
Name             | API    | Target ID

----------------------------------------
Xiaomi M2004J19C | API 29 | 5d52cadf0505
```

If you can't see your device, try running this to find the error:
```bash
npx native-run android --list --verbose    
```

Finally, to deploy the app on the android device run:
```bash
ionic build
ionic cap add android #only the first time
ionic cap copy
ionic cap sync
ionic cap run android --device
```