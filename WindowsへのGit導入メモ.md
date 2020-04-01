手順メモを残していきます。Open @ 2020.4.1 Wed.  

1. Gitのダウンロードとインストール  
  - [本家サイト](https://git-scm.com/downloads)から。一緒に`git bash`もダウンロードされるはず。  
  - [この解説サイト](https://eng-entrance.com/git-install)の手順がわかりやすかった。が、情報が少し古いので実際に表示される画面は少し異なっていた。  

2. Gitの初期設定:construction:  
  - `git bash`を立ち上げる。（検索窓から検索してでてくる？私は出てこなかった:poop:。なので、`C:/Program Files/Git/git-bash.exe`を「管理者として起動」した。）  
  - gitにユーザー名などを登録  
```
git config --global user.name YOURACCOUNT # *1
git config --global user.email YOURAEMAILADDRESS # *2
```
*1: 例えばGitHub:octocat:のアカウントとか  
*2: :octocat:に登録したときのがいいかも  

3. Visual Studio Code (VSCode) へのgit-bashの連携(VSCodeのターミナルでgit-bashを使う)  
[このサイト](https://b1tblog.com/2019/09/25/vscode-change-terminal/)を参考にしました。