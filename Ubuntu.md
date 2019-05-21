# Done this kinda thing before?
Volte is an everyday .NET Core app on .NET Core >=2.2.

# Need help?
Install the .NET Core Runtime for your version of Ubuntu:

- For Ubuntu 18.04:
  - https://dotnet.microsoft.com/download/linux-package-manager/ubuntu18-04/runtime-current
- For Ubuntu 16.04:
  - https://dotnet.microsoft.com/download/linux-package-manager/ubuntu16-04/runtime-current
- For Ubuntu 14.04:
  - https://dotnet.microsoft.com/download/linux-package-manager/ubuntu14-04/runtime-current

Once you have the Runtime installed, follow these instructions:
1. Run the command `wget https://dl.greemdev.net/Volte/latest.zip`.
2. Install `unzip`.
  - Run `sudo apt-get install unzip` to install.
3. Once unzip is done downloading, run `unzip latest.zip`.
  - The contents of latest.zip will be unpacked.
4. Run `rm latest.zip` to get rid of the zip.
5. Run `dotnet Volte.dll` to run the bot!
  - It is recommended to get something like tmux to run the bot even when you don't have your terminal open.

**NOTE**: This will NOT automatically be updated. It is recommended that you use some sort of FTP client to update it manually. 
