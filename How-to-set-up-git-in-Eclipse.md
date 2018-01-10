How to set up git in eclipse
Open Eclipse
[[https://imgur.com/Sv3Z3Re]]
Window -> Perspective -> Open Perspective -> Other -> Git -> Open
![](https://imgur.com/b2RJrkq)
Clone a Git Repository
![](https://imgur.com/UerOiLm)
Grab the link from the repository on GitHub
![](https://imgur.com/z55Qi7L)
Paste link

[](https://i.imgur.com/x7dIIuk.png)
![](https://imgur.com/bj96Uv2)
Expand Repository -> Expand Working Tree -> right-click folder -> import projects
![](https://imgur.com/uYFpQXL)
![](https://imgur.com/aVNoiMH)
The red 'X' is due the external libraries (ex wpilib) not being included in the build path

Window -> Show View -> Package Explorer

Time to link the external libraries into the project.
![](https://imgur.com/ym6D5Ho)
Select the libraries tab.
![asdf](https://imgur.com/dXKFE70)
The 'Add External Libraries" button will open up a file explorer. 
Here are the libraries and their locations you will need to link.

| Library          	| Filepath                            	|
|------------------	|-------------------------------------	|
| CRTE_Phoenix.jar 	| C:\Users\...\wpilib\user\java\lib    	|
| cscore.jar       	| C:\Users\...\wpilib\java\current\lib 	|
| ntcore.jar       	| C:\Users\...\wpilib\java\current\lib 	|
| opencv.jar       	| C:\Users\...\wpilib\java\current\lib 	|
| WPILib.jar       	| C:\Users\...\wpilib\java\current\lib 	|
| wpiutil.jar      	| C:\Users\...\wpilib\java\current\lib 	|

It is a good idea to also link the source code as well in order to be able to explore the libraries.

Ready to upload functional code?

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
