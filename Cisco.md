### CheatSheet Config Cisco

<h3>A. Enable Telnet Management on Cisco Catalyst Switch</h3>
<pre>
enable
{enter enable password if prompted}
conf t
line vty 0 15
password {password required}
login
exit 
</pre>

<h3>B. Add a Management IP to a Cisco Catalyst Switch</h3>
Whilst still in configure terminal mode issue the following commands;
<pre>
int vlan1
ip address {IP address required} {Subnet required}
no shutdown
exit
</pre>

<h3>C. Cisco Catalyst Set an Enable Password</h3>
- If you telnet in you cant change any system settings without an enable password being set.
<pre>
enable password {Password required}
</pre>

<h3>D. Optional : Set the Cisco Catalyst Switches Default Gateway</h3>
- Just in case you need to manage the switch from another subnet, you will need to set a default gateway.
<pre>
ip default-gateway {IP address required}
</pre>

<h3>E. Enable Web Management on Cisco Catalyst Switch</h3>
- To connect to and manage the switch from a web browser execute the following command, and then exit configure terminal mode.
<pre>
ip http server
exit 
</pre>

- Finally save the changes with a “write mem” command.
<pre>
write mem
</pre>

<h3>F. Testing the Configuration</h3>
<ul><li>From a machine on the same network segment make sure you can ping the switch on its new IP address.</li>
<li>Then make sure you can “telnet” into it.</li>
<li>Open a web browser and navigate the the switches IP > Select ‘Web Console’.</li></ul>