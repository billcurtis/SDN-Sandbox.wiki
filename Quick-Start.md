# Quick Start

Here are the steps to get SDN Sandbox up and running on a **single host** :

1. Download and unzip this solution to a drive on a Intel based System with at least 64gb of RAM, 2016 (or higher) Hyper-V Installed, and , optionally, a External Switch attached to a network that can route to the Internet and provides DHCP (Getting Proxy to work is on my list).

> **Note** - It is best to use Windows Server **Desktop Experience** on a single machine as it is easier to RDP into the **Console** VM.

2. Create Sysprepped VHDX files for the 2016 Datacenter GUI and CORE installation options. Ensure that the 05-2018 Updates have been applied to both VHDX files. Windows 2019 Datacenter will work fine once the SDDC components (S2D\SDN) are unlocked later next year.

3. Create a Sysprepped VHDX file of Windows 10 1709 or higher.

4. Edit the ``.PSD1`` configuration file (do not rename it) to set:
    
    * The Password needs to be the same as the local administrator password on your physical Hyper-V Host

    * Product Keys for Datacenter, and the product key for Windows 10.  
      
    >**Warning!** The Configuration file will be copied to the console drive during install. **The product keys will be in plain text and not deleted!**     
    
    * The paths to the VHDX files that you just created.
    * Set ``HostVMPath`` where your VHDX files will reside. (*Ensure that there is at least 250gb of free space!*)
    * Optionally, set the name of your external switch that has access to the internet in the ``natExternalVMSwitchName = `` setting and optionally the VLAN for it in the ``natVLANID``. If you don't want Internet access, set ``natConfigure`` to ``$false``.

5. Download [**Windows Admin Center**](https://docs.microsoft.com/en-us/windows-server/manage/windows-admin-center/understand/windows-admin-center) and [**Remote Server Administration Tools for Windows 10**](https://www.microsoft.com/en-us/download/details.aspx?id=45520) and place the install files under their respective folders in `.\Applications`

6. On the Hyper-V Host, open up a PowerShell console (with admin rights) and navigate to the ``SDNSandbox`` folder and run ``.\New-SDNSandbox``.

7. It should take a little over an hour to deploy (if using SSD).

8. Using RDP, log into the Console with your creds: User: Contoso\Administrator Password: Password01

9. Launch the link to Windows Admin Center

10. Add the Hyper-Converged Cluster *SDNCluster* to *Windows Admin Center* with *Network Controller*: [https://nc01.contosoc.com](https://nc01.contosoc.com) and you're off and ready to go!

![Adding Hyper-Converged Cluster to Windows Admin Center with Network Controller](https://github.com/billcurtis/SDN-Sandbox/blob/dev/SDNSandbox/res/AddHCCluster.png)