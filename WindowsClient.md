Steps for building the Windows client
* Download source https://github.com/nventory/nventory/tree/master/client/windows/
* Edit nVentoryRegisterClient/Program.cs. 
  * Search for String server. Set it to the actual URL where your nVentory server is running. 
  * Search for "String password". Set it to the appropriate password for the autoreg user.
* Compile source. On Mac, you can use mono. Here are the steps
  * Go to client/windows/nVentoryRegisterClient
  * run "xbuild"
  * Binary is saved under client/windows/nVentoryRegisterClient/nVentoryRegisterClient/bin/Debug/
