
<h4>1. Download ALL Folders, SubFolders, and Files using Wget #########################</h4>
<pre>
wget -r --no-parent http://www.mysite.com/Pictures/

#or to retrieve the content, without downloading the "index.html" files:
wget -r --no-parent --reject "index.html*" http://www.mysite.com/Pictures/
</pre>
<a href="https://stackoverflow.com/a/273776">https://stackoverflow.com/a/273776</a><br>
<hr>
<h4>2. Disabling IPv6 #########################################</h4>
<p>Edit your <code>/etc/default/grub</code> configuration file with your favorite editor:</p>
<pre>
sudo vi /etc/default/grub
</pre>
<p>Your configuration should look similar to the following one:</p>
<pre>
GRUB_DEFAULT=0
GRUB_TIMEOUT_STYLE=hidden
GRUB_TIMEOUT=0
GRUB_DISTRIBUTOR=`lsb_release -i -s 2> /dev/null || echo Debian`
GRUB_CMDLINE_LINUX_DEFAULT=""
GRUB_CMDLINE_LINUX=""
</pre>
<p>Set the option <code>ipv6.disable=1</code> in <code>GRUB_CMDLINE_LINUX_DEFAULT</code> and <code>GRUB_CMDLINE_LINUX</code>. Both lines should then look like the following:</p>
<pre>
GRUB_CMDLINE_LINUX_DEFAULT="ipv6.disable=1"
GRUB_CMDLINE_LINUX="ipv6.disable=1"
</pre>
<p>If there are already other options set you need to add new ones separated by a space:</p>
<pre>
GRUB_CMDLINE_LINUX_DEFAULT="maybe-ubiquity ipv6.disable=1"
GRUB_CMDLINE_LINUX="ipv6.disable=1"
</pre>
<p>For our changes to take effect you have to update the GRUB bootloader:</p>
<pre>
sudo update-grub2
</pre>
<p>After the configuration files are updates without an error reboot your system:</p>
<pre>
sudo reboot now
</pre>
<p>Once your system is up again check the IP configuration. There should be no IPv6 addresses:</p>
<pre>
ip a
</pre>
<p>Quick extra note: If you are using a hypervisor like ESXi you may need to shut down your VM and boot it again for the IP changes to take effect in your GUI.</p>

<h4>Conclusion</h4>
<p>Using kernel boot parameters is the easiest way to disable IPv6. To enable it again remove the <code>ipv6.disable=1</code> parameter and reboot your server.</p>
<p>Artikel by https://niksec.com/completely-disable-ipv6-on-ubuntu/</p>
<hr>

<b>How to Fix ‘apt-key’ Deprecation Warning on Ubuntu</b>
<p>If you see an apt-key deprecated warning when you run apt update on Ubuntu and want to fix it, you’re in the right place
</p>
<p>In this post I walk you (and myself) through the process. See, after I followed the steps to [install TeamViewer on Ubuntu](https://www.omgubuntu.co.uk/2022/06/how-to-install-teamviewer-in-ubuntu) I noticed the following error every time I run <code>apt update:</code></p>
<pre>
W: https://linux.teamviewer.com/deb/dists/stable/InRelease: Key is stored in legacy trusted.gpg keyring (/etc/apt/trusted.gpg), see the DEPRECATION section in apt-key(8) for details.
</pre>
<p>Solusi :</p>
<pre>
cd /etc/apt
sudo cp trusted.gpg trusted.gpg.d
sudo apt update
</pre>
Cara lain
<pre>
curl http://download.cloudstack.org/release.asc | gpg --dearmor | sudo dd of=/usr/local/share/keyrings/cloudstack.gpg

deb [signed-by=/usr/local/share/keyrings/cloudstack.gpg]  http://download.cloudstack.org/ubuntu jammy 4.17 
</pre>
<hr>

<h4>Create the VLAN device using the ip command</h4>
<p>Use the <code>ip command</code> as follows for the interface eth0, and the vlan id is 5:</p>
<pre>
# ip link add link eth0 name eth0.5 type vlan id 5
# ip link
# ip -d link show eth0.5
</pre>
<p>You need to activate and add an IP address to vlan link, type:</p>
<pre>
# ip addr add 192.168.1.200/24 brd 192.168.1.255 dev eth0.5
# ip link set dev eth0.5 up
</pre>
<p>All traffic will go through the eth0 interface bith with a BLAN tag 5. Only VLAN aware devices can accept the traffic, otherwise the traffic is dropped.</p>

<b>How can I remove VLAN ID 5?</b>
<p>Type the following commands</p>
<pre>
# ip link set dev eth0.5 down
# ip link delete eth0.5
</pre>

</p>
