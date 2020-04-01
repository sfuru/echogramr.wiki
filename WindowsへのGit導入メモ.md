Windows環境への`Git`導入メモを残していきます。Open @ 2020.4.1 Wed.  
---  
Windowsにgit環境を導入して整えるのに苦労しておる。(by JK-junkin)  

1. Gitのダウンロードとインストール  
  - [本家サイト](https://git-scm.com/downloads)から。一緒に`git bash`もダウンロードされるはず。  
  - [この解説サイト](https://eng-entrance.com/git-install)の手順がわかりやすかった。が、情報が少し古いので実際に表示される画面は少し異なっていた。  

2. Gitの初期設定  
  - `git bash`を立ち上げる。（検索窓から検索してでてくる？私は出てこなかった:poop:。なので、`C:/Program Files/Git/git-bash.exe`を「管理者として起動」した。）  
  - gitにユーザー名などを登録  
```
git config --global user.name YOURACCOUNT # 例えばGitHub:octocat:のアカウントとか  
git config --global user.email YOURAEMAILADDRESS # :octocat:に登録したときのがいいかも  
```