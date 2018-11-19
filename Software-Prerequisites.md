### Required VHDX files:

 **GUI.vhdx** - Sysprepped Desktop Experience version of Windows Server 2016/2019 **Datacenter**. Only Windows Server 2016 or Windows 2019 Datacenter is supported. Other releases such as Server Datacenter 1809 are not supported as they do not support S2D
           
  >**Note:** Server 2016 will require KB4103723 or higher updates to be applied to the VHDX file (use DISM). SDN is not available yet in the RTM version of Server 2019, but will be in the future.
  
**CORE.vhdx** - Same requirements as GUI.vhdx except the Core installation from the same media that the GUI.VHDX file is placed from.

**Console.vhdx** - A Sysprepped version of Windows 10. The version used throughout the development of SDN Sandbox was version 1709.

>**Note:** Product Keys WILL be required to be entered into the Configuration File. If you are using VL media, use the [KMS Client Keys](https://docs.microsoft.com/en-us/windows-server/get-started/kmsclientkeys) keys for the version of Windows you are installing.

## Required Software

[**Windows Admin Center**](https://docs.microsoft.com/en-us/windows-server/manage/windows-admin-center/understand/windows-admin-center) - The latest version of Windows Admin Center's MSI installer file should be at the root of the *Windows Admin Center* folder under *.\Applications*

[**Remote Server Administration Tools for Windows 10**](https://www.microsoft.com/en-us/download/details.aspx?id=45520) - 
Download and place the RSAT .MSU file specific to the version of Windows Server that you are deploying to the *RSAT* folder under *.\Applications*