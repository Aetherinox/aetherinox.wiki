<p align="center"><img src="images/gitkracker/banner.png" width="860"></p>
<h1 align="center"><b>GitKracker</b></h1>

<br />

This section explains how to setup and use GitKracker.
GitKracker is a license key generator for the program GitKracken that was developed using `NodeJS` and `Yarn`.

<br />

---

<br />

**NOTE (MacOS):**
```
I do not use MacOS. When I write documentation, I like to go through step-by-step to ensure 
the information is right. If anyone wants to write up a MacOS set of instructions that are 
accurate, they can be added here.

The patches however, are compatible with Mac. You may be able to follow the Linux
instructions and get a good idea of what you need to do with MacOS.
```

<br />

---

<br />

<br />

<div align="center">

![Static Badge](https://img.shields.io/badge/notice-This%20repo%20contains%20no%20actual%20files%20to%20GitKracker.%20Just%20instructions%20on%20how%20to%20use.-%23fc034e?style=for-the-badge&logo=github)

</div>

<br />

<br />

<br />
<p align="center"><img style="width: 80%;text-align: center;" src="images/gitkracker/preview-01.png"></p>
<br />

## Table of Contents <!-- omit from toc -->
- [Compatibility](#compatibility)
- [Clients](#clients)
  - [Desktop Client](#desktop-client)
    - [Windows](#windows)
      - [Option 1 - Patcher](#option-1---patcher)
      - [Option 2 - Prepatched](#option-2---prepatched)
    - [Linux](#linux)
      - [Option 1 - Patcher](#option-1---patcher-1)
      - [Option 2 - Prepatched](#option-2---prepatched-1)
  - [Serverless Client](#serverless-client)
    - [Windows](#windows-1)
    - [Linux](#linux-1)

<br />

---

<br />

# Compatibility
GitKracker has been tested and works with the following versions of GitKracken:
- v7.x.x
- v8.x.x
- v9.x.x

<br /><br />

<div align="center">

**[`^        back to top        ^`](#table-of-contents-)**

</div>

<br /><br />

---

<br /><br />

# Clients
The following is a list of available GitKracken clients you can pick from.

| Client | Desc | View Instructions |
| --- | --- | --- |
| [GitKraken Desktop Client](#desktop-client) | Normal client that most users will want to utilize | [here](#desktop-client)
| [GitKraken Serverless Client](#serverless-client) | For teams and enterprises who work in a disconnected development environment | [here](#serverless-client)

<br />

## Desktop Client
The GitKraken Desktop Client is the normal client that most users will want to utilize. It is a fully functioning alternative to the other popular Git client [Github Desktop](https://desktop.github.com/)

If you are unsure of which client to install, then this Desktop client is very likely the one you'll want.

<br />

To install this client, execute one of the below files. They are located in the package you downloaded with the patcher:

| OS | Setup File |
| --- | --- |
| Linux <br> <sup>Ubuntu LTS 18.04+, Debian 9+</sup> | `GitKraken v9.11.0 (Aetherx)\GitKraken\Desktop Client\GitKraken-v9.11.0-linux-x64.deb` |
| Linux <br> <sup>RHEL 7+, CentOS 7+, Fedora 34+</sup> | `GitKraken v9.11.0 (Aetherx)\GitKraken\Desktop Client\GitKraken-v9.11.0-linux-x64.rpm` |
| Linux <br> <sup>Ubuntu LTS 18.04+, Debian 9+</sup> | `GitKraken v9.11.0 (Aetherx)\GitKraken\Desktop Client\GitKraken-v9.11.0-linux-x64.tar.gz` |
| MacOS OSX 10 <br> <sup>Intel</sup> | `GitKraken v9.11.0 (Aetherx)\GitKraken\Desktop Client\GitKraken-v9.11.0-macosx10-x64.dmg` |
| MacOS OSX 11 <br> <sup>Apple Silicon</sup> | `GitKraken v9.11.0 (Aetherx)\GitKraken\Desktop Client\GitKraken-v9.11.0-macosx11-x64.dmg` |
| Windows <br> <sup>64-bit</sup>| `GitKraken v9.11.0 (Aetherx)\GitKraken\Desktop Client\GitKraken-v9.11.0-win-x64.exe` |

<br />

Once you have installed one of the above clients, close out the program completely.

Next, depending on your operating system, follow the instructions below:

<br /><br />

<div align="center">

**[`^        back to top        ^`](#table-of-contents-)**

</div>

<br /><br />

---

<br /><br />

### Windows
We need to apply a patch so that you can have a fully activated **Pro License** for GitKracken.

Before you start doing the steps below, quickly read through them. Several options are given, and you should pick only one choice. Don't do them all.

There are two options for patching GitKracken, you can choose the one you wish to use:

- Option 1: [Patch using NodeJS Patcher](#option-1---patcher)
- Option 2: [Install Pre-Patched File](#option-2---prepatched)

<br />
<br />

#### Option 1 - Patcher
Before completing these steps, ensure you following the steps in the [previous section](#desktop-client). You must have GitKracken installed and fully closed before you continue.

This method has you patch your copy of GitKracken using an included patcher script which requires a few things to be installed.

First, install `NodeJS`. You can install it either by downloading the install script, or by opening Powershell as an Administrator and running a few commands.

To **download** NodeJS using the install script, download the installer at the URL below. Install only one. If you're running Windows 11, then you need to select the `x64-bit` installer.
- [NodeJS v21.5.0 x64-bit](https://nodejs.org/dist/v21.5.0/node-v21.5.0-x64.msi)
- [NodeJS v21.5.0 x32-bit](https://nodejs.org/dist/v21.5.0/node-v21.5.0-x86.msi)

<br />

If you want to install `NodeJS` using **Powershell**, open your Windows Start Menu, type `Powershell`, when you find the icon, right click on it and select `Run As Administrator`.

<br />

<p align="center"><img style="width: 30%;text-align: center;" src="images/gitkracker/howto-01.png"></p>

<br />

A window should open, inside that window, execute the command:

```shell
winget install nodejs
```

<br />

You should see NodeJS begin installing. If Powershell does nothing or simply returns the character `/`, confirm what version of winget you have installed by running the command:

```shell
winget --info
```

If you see it output a version such as `1.2` or `1.3` like the example below:

```console
Windows Package Manager v1.2.x
```

This means you are running an extremely old version of winget. At the time of writing these instructions, winget `v1.6` is available, which you need to install by executing the following command in powershell:

```shell
powershell -command "Add-AppxPackage https://github.com/microsoft/winget-cli/releases/latest/download/Microsoft.DesktopAppInstaller_8wekyb3d8bbwe.msixbundle"
```

After winget updates, confirm the version you are now running by executing:

```shell
winget --info
```

Which should display something similar to:

```console
Windows Package Manager v1.6.3482
```

You now have an updated version of winget, go back and try installing NodeJS again:

```shell
winget install nodejs
```

You should definitely have nodejs installed now. which you can confirm by running the command:

```shell
node --version
npm --version
```

<br />

<p align="center"><img style="width: 50%;text-align: center;" src="images/gitkracker/howto-02.gif"></p>

<br />

This should output:

```
v21.5.0
v10.2.4
```

<br />

If Powershell says that it cannot find the cmdlet / command, you may need to completely close Powershell, and then re-open a new Powershell window. Make sure you right click on Powershell and select `Run As Administrator`.

<br />

<p align="center"><img style="width: 30%;text-align: center;" src="images/gitkracker/howto-01.png"></p>

<br />

We now need to install `Yarn` which is much easier. First we need to adjust your execution policy so that it will allow you to install Yarn. Run the command:

```shell
Set-ExecutionPolicy Unrestricted
```

<br />

The above command should output the following text:

```
Execution Policy Change

The execution policy helps protect you from scripts that you do not trust. Changing the execution policy might expose
you to the security risks described in the about_Execution_Policies help topic at
https:/go.microsoft.com/fwlink/?LinkID=135170. Do you want to change the execution policy?

[Y] Yes  [A] Yes to All  [N] No  [L] No to All  [S] Suspend  [?] Help (default is "N"):
```

Press the letter `A` for **Yes to All** on your keyboard and press enter.

Then install `Yarn` by running the command:

```shell
npm install --global yarn
```

This should install everything you need to now run the patcher.

<br />

Once again, make sure you have a Powershell window open that is ran as Administrator and change directories to the folder where the patcher exists.

```shell
cd x:\path\to\GitKraken v9.11.0 (Aetherx)\GitKraken\Desktop Client\Patch\Patcher\
```

Replace `x` with the drive you downloaded the files to. Then execute the yarn command to build:

```shell
yarn build
```

And finally, run the patcher:

```shell
yarn gitkracker patch
```

This command should show the following:

<br />

<p align="center"><img style="width: 90%;text-align: center;" src="images/gitkracker/preview-01.png"></p>

<br />

The patcher will also create a backup of your original `app.asar` file and place the backup next to the original in the directory:

```shell
%LocalAppData%\gitkraken\app-9.11.0\resources\app.asar.XXXXXXXXXXXX.backup
```

<br />

Replace `app-9.11.0` with the version you are installing in case you run this patcher on a newer version than when this documentation was written.

<br />

After the patcher has completed, you may also want to block the official GitKracken servers from communicating with your machine. You can do this by modifying your Windows `Host` file which is located in:

```shell
%SystemRoot%\System32\Drivers\etc\hosts
```

Once the file is open, add the following new rule:

```
0.0.0.0 release.gitkraken.com 
0.0.0.0 api.gitkraken.com 
0.0.0.0 gloapi.gitkraken.com 
```

If you want to add this new rule without having to manually open the file, open your Windows Terminal, Command Prompt, or Powershell and copy the multi-line command below, and then paste it into your opened Terminal:

```shell
(
echo.
echo # GitKraken Block Host
echo 0.0.0.0 release.gitkraken.com
echo 0.0.0.0 api.gitkraken.com 
echo 0.0.0.0 gloapi.gitkraken.com 
)>"%SystemRoot%\System32\Drivers\etc\hosts"
```

You should now be able to launch the GitKracken Client and it display in the bottom right that you're now using **Pro**.

<br />

<p align="center"><img style="width: 90%;text-align: center;" src="images/gitkracker/preview-03.png"></p>

<br /><br />

<div align="center">

**[`^        back to top        ^`](#table-of-contents-)**

</div>

<br /><br />

---

<br /><br />

#### Option 2 - Prepatched
<sup>**WARNING**: This method only works if you have install `GitKracken v9.11.0`. If you install GitKracken using an installer you downloaded from GitKracken's official website and the version number is different; you cannot use this method. You must use the [NodeJS Patcher option](#option-1---patcher) above and patch your own new version.</sup>

<br />

Before completing these steps, ensure you following the steps in the [previous section](#desktop-client). You must have GitKracken installed and fully closed before you continue.

<br />

Your download should have included a pre-patched file called `app.asar` which is located in:

```
GitKraken v9.11.0 (Aetherx)\GitKraken\Desktop Client\Patch\Prepatched\Windows\app.asar
```

<br />

Copy `app.asar` in the `Prepatched` folder and then navigate to:

```
%LocalAppData%\gitkraken\app-9.11.0\resources
```

<br />

You can go directly to this folder by clicking your Windows Start Menu, and clicking `Run`, then paste the path above and press enter.

<br />

It is highly recommended that when you go to the `resources` folder, you backup the existing `app.asar` by renaming it to `app.asar.backup`.

<br />

Then paste the `app.asar` file you copied in the steps above. This should patch your copy of GitKracken.

<br />

After the patcher has completed, you may also want to block the official GitKracken servers from communicating with your machine. You can do this by modifying your Windows `Host` file which is located in:

```shell
%SystemRoot%\System32\Drivers\etc\hosts
```

Once the file is open, add the following new rule:

```
0.0.0.0 release.gitkraken.com 
0.0.0.0 api.gitkraken.com 
0.0.0.0 gloapi.gitkraken.com 
```

If you want to add this new rule without having to manually open the file, open your Windows Terminal, Command Prompt, or Powershell and copy the multi-line command below, and then paste it into your opened Terminal:

```shell
(
echo.
echo # GitKraken Block Host
echo 0.0.0.0 release.gitkraken.com
echo 0.0.0.0 api.gitkraken.com 
echo 0.0.0.0 gloapi.gitkraken.com 
)>"%SystemRoot%\System32\Drivers\etc\hosts"
```

You should now be able to launch the GitKracken Client and it display in the bottom right that you're now using **Pro**.

<br />

<p align="center"><img style="width: 90%;text-align: center;" src="images/gitkracker/preview-06.png"></p>

<br /><br />

<div align="center">

**[`^        back to top        ^`](#table-of-contents-)**

</div>

<br /><br />

---

<br /><br />

### Linux
We need to apply a patch so that you can have a fully activated **Pro License** for GitKracken.

Before you start doing the steps below, quickly read through them. Several options are given, and you should pick only one choice. Don't do them all.

There are two options for patching GitKracken, you can choose the one you wish to use:

- Option 1: [Patch using NodeJS Patcher](#option-1---patcher-1)
- Option 2: [Install Pre-Patched File](#option-2---prepatched-1)

<br />
<br />

#### Option 1 - Patcher
Before completing these steps, ensure you following the steps in the [previous section](#gitkracker-desktop-client). You must have GitKracken installed and fully closed before you continue.

This method has you patch your copy of GitKracken using an included patcher script which requires a few things to be installed.

First, install `NodeJS`. You can install it either by downloading the install script, or by opening the Linux Terminal and running a few commands.

To download NodeJS using the install script, download the installer at the URL below.
- [NodeJS v21.5.0 Linux x64-bit](https://nodejs.org/dist/v21.5.0/node-v21.5.0-linux-x64.tar.gz)

<br />

If you want to install `NodeJS` using **Terminal**, open your Linux terminal and run the following commands in order:

```shell
sudo apt-get update
```

```shell
sudo apt-get install -y ca-certificates curl gnupg
```

```shell
sudo mkdir -p /etc/apt/keyrings
```

```shell
curl -fsSL https://deb.nodesource.com/gpgkey/nodesource-repo.gpg.key | sudo gpg --dearmor -o /etc/apt/keyrings/nodesource.gpg
```

Then in your terminal, paste the line below to tell the system what version of NodeJS to install:

```shell
NODE_MAJOR=21
```

Then add the NodeJS repository by executing the below command:

```shell
echo "deb [arch=amd64 signed-by=/etc/apt/keyrings/nodesource.gpg] https://deb.nodesource.com/node_$NODE_MAJOR.x nodistro main" | sudo tee /etc/apt/sources.list.d/nodesource.list
```

Now install NodeJS:

```
sudo apt-get update
sudo apt-get install nodejs -y
```

Follow the on-screen prompts to confirm the download by pressing `Y`. Once everything is installed, you can confirm NodeJS is installed by running:

```shell
node --version
npm --version
```

<br />

<p align="center"><img style="width: 50%;text-align: center;" src="images/gitkracker/howto-03.gif"></p>

<br />

Which should output:

```shell
v21.5.0
v10.2.4
```

This patcher has been confirmed to work on NodeJS v16, v18, v20, and v21.

Next, install `Yarn` with the command:

```shell
sudo npm install -g yarn
```

Next, we need to run our patcher. Make sure that you have GitKraken installed on your system, if not, do that before you proceed to run the patcher with the instructions below.

If you don't have GitKraken installed and attempt to run the patcher, you will receive the following error:

<br />

<p align="center"><img style="width: 90%;text-align: center;" src="images/gitkracker/preview-04.png"></p>

<br />

Change directories in terminal to the location where you have the patcher:

```shell
cd "/GitKraken v9.11.0 (Aetherx)/GitKraken/Desktop Client/Patch/Prepatched/Linux/"
```

and then execute the yarn command to build:

```shell
yarn build
```

And finally, run the patcher:

```shell
sudo yarn gitkracker patch
```

<br />

If the patcher runs successfully, you should see:

<br />

<p align="center"><img style="width: 90%;text-align: center;" src="images/gitkracker/preview-05.png"></p>

<br />

The patcher will also create a backup of your original app.asar file and place the backup next to the original in the directory:

```shell
/usr/share/gitkraken/resources/app.asar.XXXXXXXXXXXX.backup
```

<br />

After the patcher has completed, you may also want to block the official GitKracken servers from communicating with your machine. You can do this by modifying your Windows `Host` file which is located in:

```shell
/etc/hosts
```

Once the file is open, add the following new rule:

```
0.0.0.0 release.gitkraken.com 
0.0.0.0 api.gitkraken.com 
0.0.0.0 gloapi.gitkraken.com 
```

If you want to add this new rule without having to manually open the file, open your Linux Terminal and copy the command below, and then paste it into your opened Terminal:

```shell
echo "0.0.0.0 release.gitkraken.com" | sudo tee /etc/hosts
echo "0.0.0.0 api.gitkraken.com " | sudo tee /etc/hosts
echo "0.0.0.0 gloapi.gitkraken.com  " | sudo tee /etc/hosts
```

If you get a **Permission Denied** error, execute the command:

```shell
su
```

Then enter your root password, and then try the `echo` command above, again.

You should now be able to launch the GitKracken Client and it display in the bottom right that you're now using **Pro**.

<br />

<p align="center"><img style="width: 90%;text-align: center;" src="images/gitkracker/preview-06.png"></p>

<br /><br />

<div align="center">

**[`^        back to top        ^`](#table-of-contents-)**

</div>

<br /><br />

---

<br /><br />

#### Option 2 - Prepatched
<sup>**WARNING**: This method only works if you have install `GitKracken v9.11.0`. If you install GitKracken using an installer you downloaded from GitKracken's official website and the version number is different; you cannot use this method. You must use the [NodeJS Patcher option](#option-1---patcher-1) above and patch your own new version.</sup>

<br />

Before completing these steps, ensure you following the steps in the [previous section](#gitkracker-desktop-client). You must have GitKracken installed and fully closed before you continue.

<br />

Your download should have included a pre-patched file called `app.asar` which is located in:

```
/GitKraken v9.11.0 (Aetherx)/GitKraken/Desktop Client/Patch/Prepatched/Linux/app.asar
```

<br />

Copy `app.asar` in the `Prepatched` folder and then navigate to:

```
/usr/share/gitkraken/resources/
```

<br />

It is highly recommended that when you go to the `resources` folder, you backup the existing `app.asar` by renaming it to `app.asar.backup`.

<br />

Then paste the `app.asar` file you copied in the steps above. This should patch your copy of GitKracken.

<br />

After the patcher has completed, you may also want to block the official GitKracken servers from communicating with your machine. You can do this by modifying your Windows `Host` file which is located in:

```shell
/etc/hosts
```

Once the file is open, add the following new rule:

```
0.0.0.0 release.gitkraken.com 
0.0.0.0 api.gitkraken.com 
0.0.0.0 gloapi.gitkraken.com 
```

If you want to add this new rule without having to manually open the file, open your Linux Terminal and copy the command below, and then paste it into your opened Terminal:

```shell
echo "0.0.0.0 release.gitkraken.com" | sudo tee /etc/hosts
echo "0.0.0.0 api.gitkraken.com " | sudo tee /etc/hosts
echo "0.0.0.0 gloapi.gitkraken.com  " | sudo tee /etc/hosts
```

If you get a **Permission Denied** error, execute the command:

```shell
su
```

Then enter your root password, and then try the `echo` command above, again.

You should now be able to launch the GitKracken Client and it display in the bottom right that you're now using **Pro**.

<br />

<p align="center"><img style="width: 90%;text-align: center;" src="images/gitkracker/preview-06.png"></p>

<br /><br />

<div align="center">

**[`^        back to top        ^`](#table-of-contents-)**

</div>

<br /><br />

---

<br /><br />

## Serverless Client
**GitKraken Client On-Premise Serverless** (also known as GitKraken Stand-Alone or simply GitKraken Serverless) is built for teams and enterprises who work in a disconnected development environment. You get most of the same core GitKraken features, along with these additional benefits:

- For use without internet
- No account creation required
- No server installation

<br />

**A Note About The License Generator Included:**
The Serverless client patch `License.exe` was not developed by Aetherinox. I have used it, but the internal components of it are unknown. From the checks I've done on the file, it appears safe and makes no outside calls to any servers / websites. Windows Defender will however hit on this file, so if you transfer it to your computer, you may have to add an exception rule / allow it. It is the same patch that is used in GitKracken Serverless 0-Day Releases.

<br />

To install this client, execute one of the below files. They are located in the package you downloaded with the patcher:

| OS | Setup File |
| --- | --- |
| Linux <br> <sup>Ubuntu LTS 18.04+, Debian 9+</sup> | `GitKraken v9.11.0 (Aetherx)\GitKraken\Serverless Client\GitKraken-v9.11.0-Serverless-linux-x64.deb` |
| Linux <br> <sup>RHEL 7+, CentOS 7+, Fedora 34+</sup> | `GitKraken v9.11.0 (Aetherx)\GitKraken\Serverless Client\GitKraken-v9.11.0-Serverless-linux-x64.rpm` |
| Linux <br> <sup>Ubuntu LTS 18.04+, Debian 9+</sup> | `GitKraken v9.11.0 (Aetherx)\GitKraken\Serverless Client\GitKraken-v9.11.0-Serverless-linux-x64.tar.gz` |
| MacOS OSX 10 <br> <sup>Intel</sup> | `GitKraken v9.11.0 (Aetherx)\GitKraken\Serverless Client\GitKraken-v9.11.0-Serverless-macosx10-x64.dmg` |
| MacOS OSX 11 <br> <sup>Apple Silicon</sup> | `GitKraken v9.11.0 (Aetherx)\GitKraken\Serverless Client\GitKraken-v9.11.0-Serverless-macosx11-x64.dmg` |
| Windows <br> <sup>64-bit</sup>| `GitKraken v9.11.0 (Aetherx)\GitKraken\Serverless Client\GitKraken-v9.11.0-Serverless-windows-x64.exe` |

<br />

Once you have installed one of the above clients, close out the program completely.

<br />

Next, depending on your operating system, follow the instructions below:

<br /><br />

<div align="center">

**[`^        back to top        ^`](#table-of-contents-)**

</div>

<br /><br />

---

<br /><br />

### Windows

You must activate the `License.exe` binary file and generate a license key file. With Powershell open, navigate to the `Patch` folder:

```shell
cd x:\path\to\GitKraken v9.11.0 (Aetherx)\GitKraken\Serverless Client\Patch\Windows\
```

Then execute the binary file with the following syntax to generate a new license key:

```shell
./License.exe "Your Name" 1
```

The command above requires your `name` and `number of users` that the license is valid for. In most cases, just enter `1`.

A `license.dat` file will be generated. 

When you first launch the GitKraken Serverless Client, you will be prompted to load the `.dat` license file that you generated earlier.

You may also want to block the official GitKracken servers from communicating with your machine. You can do this by modifying your Windows `Host` file which is located in:

```shell
%SystemRoot%\System32\Drivers\etc\hosts
```

Once the file is open, add the following new rule:

```
0.0.0.0 release.gitkraken.com 
0.0.0.0 api.gitkraken.com 
0.0.0.0 gloapi.gitkraken.com 
```

If you want to add this new rule without having to manually open the file, open your Windows Terminal, Command Prompt, or Powershell and copy the multi-line command below, and then paste it into your opened Terminal:

```shell
(
echo.
echo # GitKraken Block Host
echo 0.0.0.0 release.gitkraken.com
echo 0.0.0.0 api.gitkraken.com 
echo 0.0.0.0 gloapi.gitkraken.com 
)>"%SystemRoot%\System32\Drivers\etc\hosts"
```

You should now be able to launch the GitKracken Serverless Client and it display in the bottom right that you're now using **Pro**.

<br /><br />

<div align="center">

**[`^        back to top        ^`](#table-of-contents-)**

</div>

<br /><br />

---

<br /><br />

### Linux

You must activate the `License` binary file and generate a license key file. With your Terminal open, navigate to the `Patch` folder:

```shell
cd /GitKraken v9.11.0 (Aetherx)/GitKraken/Serverless Client/Patch/Linux/
```

Then set the `License` binary to be `executable` by running the command:
```shell
chmod +x License
```

Then generate a license key by running the command:

```shell
./License "Your Name" 1
```

The command above requires your `name` and `number of users` that the license is valid for. In most cases, just enter `1`.

A `license.dat` file will be generated. 

When you first launch the GitKraken Serverless Client, you will be prompted to load the `.dat` license file that you generated earlier.

You may also want to block the official GitKracken servers from communicating with your machine. You can do this by modifying your Windows `Host` file which is located in:

```shell
/etc/hosts
```

Once the file is open, add the following new rule:

```
0.0.0.0 release.gitkraken.com 
0.0.0.0 api.gitkraken.com 
0.0.0.0 gloapi.gitkraken.com 
```

If you want to add this new rule without having to manually open the file, open your Linux Terminal and copy the command below, and then paste it into your opened Terminal:

```shell
echo "0.0.0.0 release.gitkraken.com" | sudo tee /etc/hosts
echo "0.0.0.0 api.gitkraken.com " | sudo tee /etc/hosts
echo "0.0.0.0 gloapi.gitkraken.com  " | sudo tee /etc/hosts
```

If you get a **Permission Denied** error, execute the command:

```shell
su
```

Then enter your root password, and then try the `echo` command above, again.

You should now be able to launch the GitKracken Serverless Client and it display in the bottom right that you're now using **Pro**.

<br />

<p align="center"><img style="width: 90%;text-align: center;" src="images/gitkracker/preview-06.png"></p>

<br /><br />

<div align="center">

**[`^        back to top        ^`](#table-of-contents-)**

</div>

<br /><br />

---

<br /><br />
