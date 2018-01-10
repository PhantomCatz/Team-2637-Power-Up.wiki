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
