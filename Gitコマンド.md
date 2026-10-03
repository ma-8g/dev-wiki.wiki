## 参考サイト
* [Learn Git Branching](https://learngitbranching.js.org/?locale=ja)
* [Git Immersion](https://gitimmersion.com/index.html)

## 初期設定
EXECUTE:
```
git config --global user.name "Your Name"
git config --global user.email "your_email@whatever.com"
```

## エイリアス
$HOMEディレクトリの .gitconfig ファイルに以下を追加する。  
.gitconfig:
```
[alias]
  co = checkout
  ci = commit
  st = status
  sw = switch
  br = branch
  hist = log --pretty=format:'%h %ad | %s%d [%an]' --graph --date=short
  type = cat-file -t
  dump = cat-file -p
```