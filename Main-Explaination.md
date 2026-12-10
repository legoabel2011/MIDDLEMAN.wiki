every gme is a .zip file containg a "Code" html file(defined by vars), a "poster" png file and a "vars" txt file
here's an example of what a Vars normally looks like: 
[randomletters]
Title: anything
Code: main.html
{defvars:"EpicVar", "link.link", "Var2", "link.link"}
-- comment example

To integrate Vars in HTML, just find the original link mentioned in the html and replace it with the exact name of the var(name, not the link), but be careful naming the var because any instance where the name is used, will be automatically replaced by the var's current setting

You can store some local files by mentioning them in the code html, First add a folder named "lc" and put your files there, and put it as a link(similar to vars) as "lc/file.file"(the actual name and file extension has to be put there)

The poster is just a simple poster, recommended to be 600x800 (not 600x900), just save it as "poster.png" in the root directory
After all that is done, just zip all files in the root directory (and the lc folder if your gme uses one) and test it yourself, once all that is done, you're good to go :)