
---
# Merge with other repository

## Merge to the main branch
Current repository: repo c  
Repository to merge: repo a  
```
# Assume you are currently in repo c
$ git remote add -f repo-a git@github.com:vaibhavmule/repo-a.git

# Merge the added repository
# $ git merge <Repository name>/<Branch name> --allow-unrelated-histories
$ git merge repo-a/master --allow-unrelated-histories
```

Refer: https://medium.com/altcampus/how-to-merge-two-or-multiple-git-repositories-into-one-9f8a5209913f

## Merge other repository's separate branch to current repository
Current repository: repo c  
Current repository and its new branch: new_branch  
Repository to merge and its branch: repo a, branch123    

```
# Assume that I'm in repo c
# Make and checkout to a new branch
$ git checkout -b new_branch

# Add repository to merge
# $ git remote add <repo-name> git@github.com:xxx/<repo-name>.git
$ git remote add repo-a git@github.com:vaibhavmule/repo-a.git

# Fetch from added repository
$ git remote update

# Merge
# $ git merge <repo-name>/<their-branch>
$ git merge repo-a/branch123 --allow-unrelated-histories

# 그러면 이제 repo c의 new_branch에 repo a의 branch123이 merge된 상태.
```

Refer: https://stackoverflow.com/questions/21353656/merge-git-repo-into-branch-of-another-repo

---

# GitHub markdown 꾸미기
https://velog.io/@seondal/Github-Readme-%EA%BE%B8%EB%AF%B8%EA%B8%B0-%EC%B4%9D%EC%A0%95%EB%A6%AC