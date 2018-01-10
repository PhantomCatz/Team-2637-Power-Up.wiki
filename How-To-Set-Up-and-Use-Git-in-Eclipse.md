How to set up git in eclipse

Open Eclipse

[[https://imgur.com/Sv3Z3Re.png]]

Window -> Perspective -> Open Perspective -> Other -> Git -> Open

[[https://imgur.com/b2RJrkq.png]]

Select Clone a Git Repository

[[https://imgur.com/UerOiLm.png]]

Copy the link from the repository on GitHub

[[https://imgur.com/z55Qi7L.png]]

Paste the link and click Next

[[https://imgur.com/x7dIIuk.png]]

Click Finish

[[https://imgur.com/bj96Uv2.png]]

Expand Repository -> Expand Working Tree -> right-click folder -> import projects

[[https://imgur.com/uYFpQXL.png]]

Hit Finish.

[[https://imgur.com/aVNoiMH.png]]

Window -> Show View -> Package Explorer

[[https://imgur.com/jXWDWXb.png]]

The red X's are due to the external libraries not being included in the build path

Linking these libraries will remedy that

[[https://imgur.com/ym6D5Ho.png]]

Select the libraries tab.

[[https://imgur.com/dXKFE70.png]]

The 'Add External Libraries" button will open up a file explorer. 
Here are the libraries and their locations you will need to link.

| Library          	| Filepath                            	|
|------------------	|-------------------------------------	|
| CRTE_Phoenix.jar 	| C:\Users\\...\wpilib\user\java\lib    |
| cscore.jar       	| C:\Users\\...\wpilib\java\current\lib |
| ntcore.jar       	| C:\Users\\...\wpilib\java\current\lib |
| opencv.jar       	| C:\Users\\...\wpilib\java\current\lib |
| WPILib.jar       	| C:\Users\\...\wpilib\java\current\lib |
| wpiutil.jar      	| C:\Users\\...\wpilib\java\current\lib |

It is a good idea to also link the source code as well in order to be able to explore the libraries.

Expand the library -> attach source -> edit

[[https://imgur.com/QSvQ6LR.png]]

Select external location -> external file -> select libraryName-sources.jar -> click ok

[[https://imgur.com/72dJiGH.png]]

***

Finished writing an important bit of code?

[[https://imgur.com/gNpJIkJ.png]]

Save your work -> go to the Git Staging

[[https://imgur.com/kyPN12f.png]]

Unstaged Changes lists all the files that have been edited in your version of the code.

The green '+' icon will add selected files over to the Staged Changes tab.

[[https://imgur.com/d6M4fHA.png]]

Add a short commit message and fill in the author and committer fields.

[[https://imgur.com/wYeJL0s.png]]

Once you hit 'commit and push', it will prompt you for your GitHub ID / email address and password.

When it's finished pushing this window will pop up to let you know it was successful

[[https://imgur.com/dz7mwPf.png]]

***

Need to grab the most recent changes?

***

TL;DR

Before Version Control

```
＼＼ 
　＼ ＼( ͡° ͜ʖ ͡°) 
　　＼ <　⌒ヽ 
　　　/ 　 へ　＼ 
　　 /　　/　 ＼　＼ 
　　 ﾚ　ノ　　　 ヽ_つ 
　　/　/ 
　 /　/| 
　(　(ヽ 
　|　| 、＼
　| 丿 ＼ ⌒)
　| |　　) /
ノ )　　Lﾉ
```

After Version Control

```
／ﾌﾌ 　　　　　　 　 ム｀ヽ 
/ ノ) 　　　　　　　　　｜ ｜
/ ｜　　( ͡° ͜ʖ ͡°） ⌒（ゝ._,ノ 
/　ﾉ⌒7⌒ヽーくー ＼　／ 
丶＿ ノ ｡　　 ノ､　｡|/ 
　　 `ヽ `ー-'_人`ーﾉ 
　　　 丶 ￣ _人'彡)
```
