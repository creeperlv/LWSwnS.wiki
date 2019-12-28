# Getting Started
## Download
### Choose the proper version
You can choose either version in `releases` or the currently developing branch `master`(Version number is most likely to 
be same with the nearest release and it will change until next release is ready.).
### Windows
#### From Releases
Just download `Win32-x64.7z` and unzip it with `7-Zip`
#### From Sources
Clone the whole project and open it with a shell (cmd or powershell etc.) then goto will stores "LWSwnS.sln" then type `dotnet build`. Then wait for the compiling. After that, the binary files and templates are in `LWSwnS/bin/Debug/netcoreapp3.0/` just copy them to where you want.
### Linux
### From Releases
Just download `linux-x64.zip` and unzip it.
#### From Sources
Download `LinuxInstall.sh` then run it in bash, the clone and compile process will automatically complete and finally generates a folder named `LWSwnS`.
## First Run
Just follow the instructions in the program.
## Using Modules.
`LWSwnS` have built-in many modules that are disabled by default configuration. You need to enable them one-by-one using command:
`Init-Module <The Path to The Module File>`

Or you can put the paths to all module file that you want to enable in a text file, the use command `initmods <Path to file>`

## Reduce Space Usage

You can reduce the space usage by following steps:
### 1. Remove modules you don't need.
### 2. Remove libraries that you no longer need.
Once you removed `PowerShellModule`, powershell runtime is no longer needed. `runtimes` folder contains all powershell runtimes. Currently removing it will only remove powershell runtime.
### 3. Remove locales that you don't need
LWSwnS currently contains two languages: en-US and zh-CN. If you don't need Chinese language, you can remove it by deleting the whole `zh-CN` folder, however, please reserve `en-US`, it's the only fallback in case that any required language file is missing in target language folder.