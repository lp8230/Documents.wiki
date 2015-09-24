1.Navi稳定版环境获取手顺如下：
repo init -u ssh://igerrit.storm:29418/Src/17Model/17Cy/manifest.git -b 17Cy/release/Navi
repo sync
repo init只要执行一次，以后每天只要执行repo sync就可以了。

(只是给本地所有仓库的分支重新命了个名字)：
repo start master --all
(只是给本地所有仓库的分支重新命了个名字)：
repo start 17cy/releasegit/Navi --all