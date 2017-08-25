#### Why DBeaver  
Recently I was looking for a simple free database viewer for PostgreSQL/Ubutu 16.04. I failed to catch up on PgAdmin3, but came across a topic on HN where various GUI tools for PostgreSQL were discussed:
[	Postage – A fast replacement for pgAdmin](https://news.ycombinator.com/item?id=14884183)
There I found 2 options that looked suitable: [DBeaver](https://dbeaver.jkiss.org/ ) and [Valentina DB](https://www.valentina-db.com/en/valentina-studio-overview).  
After checking out [DBeaver vs Valentina Studio](https://www.slant.co/versus/198/4901/~dbeaver_vs_valentina-studio) my conclusion was that DBeaver lookd a bit better, so I went for it. 
Seems a decent GUI to answer "What are the best Ubuntu GUIs for PostgreSQL?".
This post contributed as well: [You should be using DBeaver](http://alexpetralia.com/posts/2016/6/8/you-should-be-using-dbeaver)
For more options, one can also read through [ good GUI tool for PostgreSQL?](https://www.quora.com/What-is-a-good-GUI-tool-for-PostgreSQL-that-has-a-comfy-tabbed-view-for-results-and-queries-easy-sorting-and-grouping-of-results-IntelliSense-a-good-%E2%80%9Cquery-builder%E2%80%9D-to-help-with-syntax-support-for-versioning-of-SQL-code-and-a-good-debug-mode)
#### Installing DBeaver  
I used the Debian package - Linux Debian package 64 bit (installer). Take it here: [DBeaver Downloads](https://dbeaver.jkiss.org/download/)
1. Make sure to download the correct installer according to your operating system architecture (32 or 64-bit)
2. [Download the installer from this page](https://dbeaver.jkiss.org/download/)
3. Once the download is complete, launch your terminal, go to the download location, here run: `sudo dpkg -i dbeaver-ce_4.1.3_amd64.deb` (sudo dpkg -i yourdbeaverversionhere)
4. Once the installation process is complete, launch it from the Applications menu
#### Fixing error
Actually, here I've got an error at this step (after clicking DBeaver's icon from the menu):
```
A Java Runtime Environment (JRE) or Java Development Kit (JDK) must be available in order to run Dbeaver. No Java virtual machine was found after searching the following locations: /usr/share/dbeaver/jre/bin/java java in your current PATH
```
Also, in the terminal:
```
The following packages have unmet dependencies: 
Dbeaver-ce: Depends: openjdk-8-jre-headless but it is not installed or java-runtime-headless
E: Unmet dependencies. Try using -f.
```
A java runtime environment jre or java development kit jdk must be available in order to run DBeaver. This answer helped:  [Error while installing DBeaver On Ubuntu 14.04](https://askubuntu.com/questions/710018/error-while-installing-dbeaver-on-ubuntu-14-04)
As recommended, I've done 1 more command and DBeaver got up and running:
`sudo apt-get -f install`
So the full trace of DBeaver installation could look like this:
```
cd yourfolder
wget http://dbeaver.jkiss.org/files/dbeaver-ce_latest_amd64.deb
sudo dpkg -i dbeaver-ce_latest_amd64.deb
sudo apt-get -f install
```

Various useful links:  
[Connecting to your database in DBeaver](https://github.com/serge-rider/dbeaver/wiki/Connect-to-database)   
[How To Install and Use PostgreSQL on Ubuntu 16.04 ](https://www.digitalocean.com/community/tutorials/how-to-install-and-use-postgresql-on-ubuntu-16-04)    
[Creating and Managing Database Connections with DBeaver plugin for Zend Studio](http://files.zend.com/help/Zend-Studio/content/create_manage_database_with_dbeaver.htm)   

