Welcome to the notes wiki!
---------------------------------
1. The Easiest Way To Clear all Data of a File<br>
<code> >fileName</code>

2. No Need To Input Historical Commands Again
<pre>
Use the history command to get a list of all historical commands you input before
Use !! to execute the previous command
Use !N to execute the Nth command in the history list
Use !$ to get the previous command’s last parameter
Let’s see an example:

vi /home/yang/medium/post 
mv !$ !$.bak
The second line of the above script is the same as:

mv /home/yang/medium/post /home/yang/medium/post.bak
</pre>

