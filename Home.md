touch README.md 创建空文件
git add READER.md git上添加文件，使其变成已跟踪状态，未跟踪状态的文件是无法提交的
git commit -m "add README" 提交
git push -u origin master 执行完这一句才是真正的提交到git上/建立新的分支

git remote add origin https://github.com/lh520xby/my-project.git


git commit -m 和 git commit -am的区别在哪里
在于a.txt文件修改之后的处理，向a.txt添加内容'a'
文件a.txt处于已跟踪，但未暂存状态。这时，如果使用git commit -m是无法提交最新版本的a.txt的，提交的只是最开始空内容的旧版本a.txt
要提交新版本a.txt，即内容为'a'的a.txt，则需要使用git add a.txt，将新版本的a.txt放到staged暂存区，然后才能使用git commit -m进行提交
而如果使用git commit -am，则可以省略git add a.txt这一步，因为git commit -am可以提交跟踪过的文件，而a.txt一开始已经被跟踪过了


注：正在提交到git上都必须使用命令git push origin 分支名

配置nginx
Last login: Mon Dec 25 08:52:39 on console
lihongdeMacBook-Air:~ lihong$ ls
Desktop		Downloads	Ideay		Movies		Pictures
Documents	IdeaProjects	Library		Music		Public
lihongdeMacBook-Air:~ lihong$ cd Documents
lihongdeMacBook-Air:Documents lihong$ ls
testCode	workspace
lihongdeMacBook-Air:Documents lihong$ cd workspace/
lihongdeMacBook-Air:workspace lihong$ ls
lihong-ceshi
lihongdeMacBook-Air:workspace lihong$ git clone -b develop git@gitlab.uccc.cc:jingle-cc/jingle-cc-web.git 
Cloning into 'jingle-cc-web'...
GitLab: The project you were looking for could not be found.
fatal: Could not read from remote repository.

Please make sure you have the correct access rights
and the repository exists.
lihongdeMacBook-Air:workspace lihong$ git clone -b develop git@gitlab.uccc.cc:jingle-cc/jingle-cc-web.git 
Cloning into 'jingle-cc-web'...
GitLab: The project you were looking for could not be found.
fatal: Could not read from remote repository.

Please make sure you have the correct access rights
and the repository exists.
lihongdeMacBook-Air:workspace lihong$ git config --list
credential.helper=osxkeychain
user.name=李红
user.email=lihong@uccc.cc
core.excludesfile=/Users/lihong/.gitignore_global
difftool.sourcetree.cmd=opendiff "$LOCAL" "$REMOTE"
difftool.sourcetree.path=
mergetool.sourcetree.cmd=/private/var/folders/zb/g_jb13t95p72tsdk_75mrbp80000gn/T/AppTranslocation/1B3D242A-9A52-441C-B1F0-1E3CB80FEBAD/d/Sourcetree.app/Contents/Resources/opendiff-w.sh "$LOCAL" "$REMOTE" -ancestor "$BASE" -merge "$MERGED"
mergetool.sourcetree.trustexitcode=true
commit.template=/Users/lihong/.stCommitMsg
core.repositoryformatversion=0
core.filemode=true
core.bare=false
core.logallrefupdates=true
core.ignorecase=true
core.precomposeunicode=true
user.name=[name]
lihongdeMacBook-Air:workspace lihong$ git clone -b develop git@gitlab.uccc.cc:jingle-cc/jingle-cc-web.git 
Cloning into 'jingle-cc-web'...
GitLab: The project you were looking for could not be found.
fatal: Could not read from remote repository.

Please make sure you have the correct access rights
and the repository exists.
lihongdeMacBook-Air:workspace lihong$ git clone -b develop git@gitlab.uccc.cc:jingle-cc/jingle-cc-web.git 
Cloning into 'jingle-cc-web'...
remote: Counting objects: 49482, done.
remote: Compressing objects: 100% (19231/19231), done.
remote: Total 49482 (delta 19376), reused 47405 (delta 17465)
Receiving objects: 100% (49482/49482), 82.76 MiB | 359.00 KiB/s, done.
Resolving deltas: 100% (19376/19376), done.
lihongdeMacBook-Air:workspace lihong$ cd 
lihongdeMacBook-Air:~ lihong$ ruby -e “ $（curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install）”
-e:1:in `<main>': undefined local variable or method `“' for main:Object (NameError)
lihongdeMacBook-Air:~ lihong$ 
lihongdeMacBook-Air:~ lihong$ 
lihongdeMacBook-Air:~ lihong$ ruby -e "$（curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"
-e:1: invalid multibyte char (UTF-8)
lihongdeMacBook-Air:~ lihong$ ruby -e "$(curl --insecure -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"
==> This script will install:
/usr/local/bin/brew
/usr/local/share/doc/homebrew
/usr/local/share/man/man1/brew.1
/usr/local/share/zsh/site-functions/_brew
/usr/local/etc/bash_completion.d/brew
/usr/local/Homebrew
==> The following existing directories will be made group writable:
/usr/local/bin
==> The following existing directories will have their owner set to lihong:
/usr/local/bin
==> The following existing directories will have their group set to admin:
/usr/local/bin
==> The following new directories will be created:
/usr/local/Cellar
/usr/local/Homebrew
/usr/local/Frameworks
/usr/local/etc
/usr/local/include
/usr/local/lib
/usr/local/opt
/usr/local/sbin
/usr/local/share
/usr/local/share/zsh
/usr/local/share/zsh/site-functions
/usr/local/var

Press RETURN to continue or any other key to abort
==> /usr/bin/sudo /bin/chmod u+rwx /usr/local/bin
Password:
==> /usr/bin/sudo /bin/chmod g+rwx /usr/local/bin
==> /usr/bin/sudo /usr/sbin/chown lihong /usr/local/bin
==> /usr/bin/sudo /usr/bin/chgrp admin /usr/local/bin
==> /usr/bin/sudo /bin/mkdir -p /usr/local/Cellar /usr/local/Homebrew /usr/local/Frameworks /usr/local/etc /usr/local/include /usr/local/lib /usr/local/opt /usr/local/sbin /usr/local/share /usr/local/share/zsh /usr/local/share/zsh/site-functions /usr/local/var
==> /usr/bin/sudo /bin/chmod g+rwx /usr/local/Cellar /usr/local/Homebrew /usr/local/Frameworks /usr/local/etc /usr/local/include /usr/local/lib /usr/local/opt /usr/local/sbin /usr/local/share /usr/local/share/zsh /usr/local/share/zsh/site-functions /usr/local/var
==> /usr/bin/sudo /bin/chmod 755 /usr/local/share/zsh /usr/local/share/zsh/site-functions
==> /usr/bin/sudo /usr/sbin/chown lihong /usr/local/Cellar /usr/local/Homebrew /usr/local/Frameworks /usr/local/etc /usr/local/include /usr/local/lib /usr/local/opt /usr/local/sbin /usr/local/share /usr/local/share/zsh /usr/local/share/zsh/site-functions /usr/local/var
==> /usr/bin/sudo /usr/bin/chgrp admin /usr/local/Cellar /usr/local/Homebrew /usr/local/Frameworks /usr/local/etc /usr/local/include /usr/local/lib /usr/local/opt /usr/local/sbin /usr/local/share /usr/local/share/zsh /usr/local/share/zsh/site-functions /usr/local/var
==> /usr/bin/sudo /bin/mkdir -p /Users/lihong/Library/Caches/Homebrew
==> /usr/bin/sudo /bin/chmod g+rwx /Users/lihong/Library/Caches/Homebrew
==> /usr/bin/sudo /usr/sbin/chown lihong /Users/lihong/Library/Caches/Homebrew
==> /usr/bin/sudo /bin/mkdir -p /Library/Caches/Homebrew
==> /usr/bin/sudo /bin/chmod g+rwx /Library/Caches/Homebrew
==> /usr/bin/sudo /usr/sbin/chown lihong /Library/Caches/Homebrew
==> Downloading and installing Homebrew...
remote: Counting objects: 95782, done.
remote: Compressing objects: 100% (11/11), done.
remote: Total 95782 (delta 4), reused 15 (delta 4), pack-reused 95767
Receiving objects: 100% (95782/95782), 21.86 MiB | 518.00 KiB/s, done.
Resolving deltas: 100% (69535/69535), done.
From https://github.com/Homebrew/brew
 * [new branch]          master     -> origin/master
 * [new tag]             0.1        -> 0.1
 * [new tag]             0.2        -> 0.2
 * [new tag]             0.3        -> 0.3
 * [new tag]             0.4        -> 0.4
 * [new tag]             0.5        -> 0.5
 * [new tag]             0.6        -> 0.6
 * [new tag]             0.7        -> 0.7
 * [new tag]             0.7.1      -> 0.7.1
 * [new tag]             0.8        -> 0.8
 * [new tag]             0.8.1      -> 0.8.1
 * [new tag]             0.9        -> 0.9
 * [new tag]             0.9.1      -> 0.9.1
 * [new tag]             0.9.2      -> 0.9.2
 * [new tag]             0.9.3      -> 0.9.3
 * [new tag]             0.9.4      -> 0.9.4
 * [new tag]             0.9.5      -> 0.9.5
 * [new tag]             0.9.8      -> 0.9.8
 * [new tag]             0.9.9      -> 0.9.9
 * [new tag]             1.0.0      -> 1.0.0
 * [new tag]             1.0.1      -> 1.0.1
 * [new tag]             1.0.2      -> 1.0.2
 * [new tag]             1.0.3      -> 1.0.3
 * [new tag]             1.0.4      -> 1.0.4
 * [new tag]             1.0.5      -> 1.0.5
 * [new tag]             1.0.6      -> 1.0.6
 * [new tag]             1.0.7      -> 1.0.7
 * [new tag]             1.0.8      -> 1.0.8
 * [new tag]             1.0.9      -> 1.0.9
 * [new tag]             1.1.0      -> 1.1.0
 * [new tag]             1.1.1      -> 1.1.1
 * [new tag]             1.1.10     -> 1.1.10
 * [new tag]             1.1.11     -> 1.1.11
 * [new tag]             1.1.12     -> 1.1.12
 * [new tag]             1.1.13     -> 1.1.13
 * [new tag]             1.1.2      -> 1.1.2
 * [new tag]             1.1.3      -> 1.1.3
 * [new tag]             1.1.4      -> 1.1.4
 * [new tag]             1.1.5      -> 1.1.5
 * [new tag]             1.1.6      -> 1.1.6
 * [new tag]             1.1.7      -> 1.1.7
 * [new tag]             1.1.8      -> 1.1.8
 * [new tag]             1.1.9      -> 1.1.9
 * [new tag]             1.2.0      -> 1.2.0
 * [new tag]             1.2.1      -> 1.2.1
 * [new tag]             1.2.2      -> 1.2.2
 * [new tag]             1.2.3      -> 1.2.3
 * [new tag]             1.2.4      -> 1.2.4
 * [new tag]             1.2.5      -> 1.2.5
 * [new tag]             1.2.6      -> 1.2.6
 * [new tag]             1.3.0      -> 1.3.0
 * [new tag]             1.3.1      -> 1.3.1
 * [new tag]             1.3.2      -> 1.3.2
 * [new tag]             1.3.3      -> 1.3.3
 * [new tag]             1.3.4      -> 1.3.4
 * [new tag]             1.3.5      -> 1.3.5
 * [new tag]             1.3.6      -> 1.3.6
 * [new tag]             1.3.7      -> 1.3.7
 * [new tag]             1.3.8      -> 1.3.8
 * [new tag]             1.3.9      -> 1.3.9
 * [new tag]             1.4.0      -> 1.4.0
 * [new tag]             1.4.1      -> 1.4.1
HEAD is now at 2259e369e Merge pull request #3590 from DomT4/completions_are_not_always_linked
==> Downloading https://homebrew.bintray.com/bottles-portable/portable-ruby-2.3.3.leopard_64.bottle.1.tar.gz
######################################################################## 100.0%
==> Pouring portable-ruby-2.3.3.leopard_64.bottle.1.tar.gz
==> Tapping homebrew/core
Cloning into '/usr/local/Homebrew/Library/Taps/homebrew/homebrew-core'...
remote: Counting objects: 4691, done.
remote: Compressing objects: 100% (4441/4441), done.
remote: Total 4691 (delta 56), reused 1044 (delta 36), pack-reused 0
Receiving objects: 100% (4691/4691), 3.83 MiB | 365.00 KiB/s, done.
Resolving deltas: 100% (56/56), done.
Tapped 4461 formulae (4,738 files, 12MB)
==> Cleaning up /Library/Caches/Homebrew...
==> Migrating /Library/Caches/Homebrew to /Users/lihong/Library/Caches/Homebrew.
==> Deleting /Library/Caches/Homebrew...
Already up-to-date.
==> Installation successful!

==> Homebrew has enabled anonymous aggregate user behaviour analytics.
Read the analytics documentation (and how to opt-out) here:
  https://docs.brew.sh/Analytics.html

==> Next steps:
- Run `brew help` to get started
- Further documentation: 
    https://docs.brew.sh
lihongdeMacBook-Air:~ lihong$ br
brctl  break  brew   
lihongdeMacBook-Air:~ lihong$ brew install nginx
==> Installing dependencies for nginx: openssl, pcre
==> Installing nginx dependency: openssl
==> Downloading https://homebrew.bintray.com/bottles/openssl-1.0.2n.sierra.bottl
######################################################################## 100.0%
==> Pouring openssl-1.0.2n.sierra.bottle.tar.gz
==> Caveats
A CA file has been bootstrapped using certificates from the SystemRoots
keychain. To add additional certificates (e.g. the certificates added in
the System keychain), place .pem files in
  /usr/local/etc/openssl/certs

and run
  /usr/local/opt/openssl/bin/c_rehash

This formula is keg-only, which means it was not symlinked into /usr/local,
because Apple has deprecated use of OpenSSL in favor of its own TLS and crypto libraries.

If you need to have this software first in your PATH run:
  echo 'export PATH="/usr/local/opt/openssl/bin:$PATH"' >> ~/.bash_profile

For compilers to find this software you may need to set:
    LDFLAGS:  -L/usr/local/opt/openssl/lib
    CPPFLAGS: -I/usr/local/opt/openssl/include

==> Summary
🍺  /usr/local/Cellar/openssl/1.0.2n: 1,792 files, 12.3MB
==> Installing nginx dependency: pcre
==> Downloading https://homebrew.bintray.com/bottles/pcre-8.41.sierra.bottle.tar
######################################################################## 100.0%
==> Pouring pcre-8.41.sierra.bottle.tar.gz
🍺  /usr/local/Cellar/pcre/8.41: 204 files, 5.3MB
==> Installing nginx
==> Downloading https://homebrew.bintray.com/bottles/nginx-1.12.2_1.sierra.bottl
######################################################################## 100.0%
==> Pouring nginx-1.12.2_1.sierra.bottle.tar.gz
==> Caveats
Docroot is: /usr/local/var/www

The default port has been set in /usr/local/etc/nginx/nginx.conf to 8080 so that
nginx can run without sudo.

nginx will load all files in /usr/local/etc/nginx/servers/.

To have launchd start nginx now and restart at login:
  brew services start nginx
Or, if you don't want/need a background service you can just run:
  nginx
==> Summary
🍺  /usr/local/Cellar/nginx/1.12.2_1: 23 files, 1MB
lihongdeMacBook-Air:~ lihong$ cd /usr/local/etc/nginx/
lihongdeMacBook-Air:nginx lihong$ ls
fastcgi.conf		mime.types		servers
fastcgi.conf.default	mime.types.default	uwsgi_params
fastcgi_params		nginx.conf		uwsgi_params.default
fastcgi_params.default	nginx.conf.default	win-utf
koi-utf			scgi_params
koi-win			scgi_params.default
lihongdeMacBook-Air:nginx lihong$ vim nginx.conf
lihongdeMacBook-Air:nginx lihong$ cd servers/
lihongdeMacBook-Air:servers lihong$ ls
lihongdeMacBook-Air:servers lihong$ vim cc.conf
lihongdeMacBook-Air:servers lihong$ ls
lihongdeMacBook-Air:servers lihong$ touch cc.conf
lihongdeMacBook-Air:servers lihong$


ssh root@172.31.1.152
TyTx!@#2016

注：先重启nginx再重启项目
nginx -c /usr/local/etc/nginx/nginx.conf启动ngnix
nginx -s reload 启动项目
ps aux | grep nginx 查看启动项目的编号
kill -9 启动项目的编号 杀死正在启动的项目
lsof -i:8080


ps -ef | grep ngnix --color 查看进程并且关键字高亮显示

/usr/local/etc/nginx/我的ngnix安装的目录

| grep 管道，左边和右边同时执行
例如：
ps -ef | grep ngnix
是指ps命令与grep同时执行

ps:将某个进程显示出来
-A 　显示所有程序。 
-e 　此参数的效果和指定"A"参数相同。
-f 　显示UID,PPIP,C与STIME栏位。 
grep命令是查找
这条命令的意思是显示有关ngnix有关的进程

ps aux 与 ps -ef 的区别
两者没太大差别，讨论这个问题，要追溯到Unix系统中的两种风格，System Ｖ风格和BSD 风格，ps aux最初用到Unix Style中，而ps -ef被用在System V Style中，两者输出略有不同。现在的大部分Linux系统都是可以同时使用这两种方式的。
ps -ef 是用标准的格式显示进程的
ps aux 是用BSD的格式来显示