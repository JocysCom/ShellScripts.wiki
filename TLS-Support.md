# Gather TLS Information from all domain computers.

![https://github.com/JocysCom/ShellScripts/tree/master/Tester/Scripts/Test_Domain_TLS_Support](https://github.com/JocysCom/ShellScripts/tree/master/Tester/Scripts/Test_Domain_TLS_Support)

You can drop **Test_Domain_TLS_Support.bat** and **Test_Domain_TLS_Support.cs** script files into any domain computer and run as Domain Administrator.

If you start **Test_Domain_TLS_Support.bat** then it will execute **Test_Domain_TLS_Support.cs** C# script, which will:

1. Gather computer names from domain controller.
2. Ask if want to collect data for Servers, Clients or all computers.
3. Identify all domain computers which are online i.e. respond to ping, NetBIOS or other requests.
3. Collect information about security protocols from registry on these servers.
4. Create **TLS_domain_servers.xml** file, which can be opened with Microsoft Excel:

![https://raw.githubusercontent.com/wiki/JocysCom/XmlTransform/Images/TlsSupportResults.png](https://raw.githubusercontent.com/wiki/JocysCom/XmlTransform/Images/TlsSupportResults.png) 
