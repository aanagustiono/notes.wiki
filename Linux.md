
<b>Download ALL Folders, SubFolders, and Files using Wget</b>
<pre>
wget -r --no-parent http://www.mysite.com/Pictures/
</pre>
#or to retrieve the content, without downloading the "index.html" files:
<pre>
wget -r --no-parent --reject "index.html*" http://www.mysite.com/Pictures/
</pre>
<a href="https://stackoverflow.com/a/273776">https://stackoverflow.com/a/273776</a><br>


