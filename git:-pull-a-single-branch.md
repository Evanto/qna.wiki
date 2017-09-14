
[git pull](https://git-scm.com/docs/git-pull)  
 
[2.5 Основы Git - Работа с удалёнными репозиториями](https://git-scm.com/book/ru/v1/%D0%9E%D1%81%D0%BD%D0%BE%D0%B2%D1%8B-Git-%D0%A0%D0%B0%D0%B1%D0%BE%D1%82%D0%B0-%D1%81-%D1%83%D0%B4%D0%B0%D0%BB%D1%91%D0%BD%D0%BD%D1%8B%D0%BC%D0%B8-%D1%80%D0%B5%D0%BF%D0%BE%D0%B7%D0%B8%D1%82%D0%BE%D1%80%D0%B8%D1%8F%D0%BC%D0%B8)    

[How to clone a specific branch in git bitbucket](https://stackoverflow.com/questions/29981000/how-to-clone-a-specific-branch-in-git-bitbucket)   
You can clone a single branch (without inadvertently cloning the whole project) with the following:   
`git clone <url> --branch <branch> --single-branch [<folder>]`   

[Pull specific branch from git](https://stackoverflow.com/questions/20033863/pull-specific-branch-from-git)   
Try:`git clone git@bitbucket.org:project/project.git -b develop_one --single-branch`   

[How to clone a specific branch in git](https://coderwall.com/p/y7hf6w/how-to-clone-a-specific-branch-in-git)   
Example: `git clone -b develop git@github.com:user/myproject.git`    

[Clone only one branch [duplicate]](https://stackoverflow.com/questions/4811434/clone-only-one-branch/14930421#14930421)   

[Setting up github and bitbucket on the same computer](https://gist.github.com/rosswd/e1afd2b0b0d515517eac)  

[Git fetch remote branch](https://stackoverflow.com/questions/9537392/git-fetch-remote-branch)  

[What is the difference between 'git pull' and 'git fetch'?](https://stackoverflow.com/questions/292357/what-is-the-difference-between-git-pull-and-git-fetch)    
In the simplest terms, `git pull` does a `git fetch` followed by a `git merge`   

problem: 
```
eva@eva-CR70-2M-CX70-2OC-CX70-2OD:~/Develop/Ruby/qna$ sudo git clone git@bitbucket.org:qna/qna.git -b module-9 --single-branch
[sudo] password for eva: 
Cloning into 'qna'...
The authenticity of host 'bitbucket.org (104.192.143.2)' can't be established.
RSA key fingerprint is SHA256:zzXQOXSRBEiUtuE8AikJYKwbHaxvSc0ojez9YXaGp1A.
Are you sure you want to continue connecting (yes/no)? y
Please type 'yes' or 'no': yes
Warning: Permanently added 'bitbucket.org,104.192.143.2' (RSA) to the list of known hosts.
Permission denied (publickey).
fatal: Could not read from remote repository.

Please make sure you have the correct access rights
and the repository exists.
eva@eva-CR70-2M-CX70-2OC-CX70-2OD:~/Develop/Ruby/qna$ git pull origin module-9
fatal: Couldn't find remote ref module-9
eva@eva-CR70-2M-CX70-2OC-CX70-2OD:~/Develop/Ruby/qna$ git clone -b 9clone module-9
fatal: repository 'module-9' does not exist
```

[Warning: Permanently added the RSA host key ...](https://community.atlassian.com/t5/Bitbucket-questions/quot-Warning-Permanently-added-the-RSA-host-key-for-IP-address/qaq-p/28906)

[Bitbucket rejects public key #87](https://github.com/protobox/protobox/issues/87)
