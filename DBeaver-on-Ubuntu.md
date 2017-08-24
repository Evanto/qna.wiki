#### Why DBeaver  
Recently I was looking for a simple free database viewer for PostgreSQL/Ubutu.   
I failed to catch up on PgAdmin3, but came across a topic on HN where various GUI tools for PostgreSQL were discussed:
[	Postage – A fast replacement for pgAdmin](https://news.ycombinator.com/item?id=14884183)
There I found 2 options that looked suitable: [DBeaver](https://dbeaver.jkiss.org/ ) and [Valentina DB](https://www.valentina-db.com/en/valentina-studio-overview).  
After checking out this comparison:
[DBeaver vs Valentina Studio](https://www.slant.co/versus/198/4901/~dbeaver_vs_valentina-studio)
I decided that DBeaver looks a bit better, so I went for it. 
#### Installing DBeaver  

#### Fixing error
This answer helped:
[Error while installing DBeaver On Ubuntu 14.04](https://askubuntu.com/questions/710018/error-while-installing-dbeaver-on-ubuntu-14-04)
```
wget http://dbeaver.jkiss.org/files/dbeaver-ce_latest_amd64.deb
sudo dpkg -i dbeaver-ce_latest_amd64.deb
sudo apt-get -f install
```
