# GIT使用BeyondCompare3合并冲突文件 #

在```.gitconfig```里面添加

```
[diff]     
    tool = bc3  
[difftool "bc3"]     
    cmd = \"d:/Beyond Compare 3/BCompare.exe\" \"$LOCAL\" \"$REMOTE\"     
[difftool]     
    prompt = false     
[merge]  
    tool = bc3     
[mergetool "bc3"]     
    cmd =\"d:/Beyond Compare 3/BCompare.exe\" \"$LOCAL\" \"$REMOTE\" \"$BASE\" \"$MERGED\"          
    trustExitCode = true    
[mergetool]
    leepBackup = fase
```

路径设置成自己的BC3的安装目录