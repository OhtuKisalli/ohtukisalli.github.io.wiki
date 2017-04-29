# Deploying to production

Contents:
1. Environments/branches
2. Instuctions

## 1. Environments / branches

Environments:
* Develoment / CI "Dev-front"
  * https://github.com/OhtuKisalli/ohtukisalli.github.io
  * Branches:
    * **Master**: CI - live at https://ohtukisalli.github.io/
    * **Prodution-beta**: Mirror of productionRepository/masterBranch
    * **Feature-branch**: Development of new features
* Production "Beta"
  * https://github.com/OhtuKisalli/beta.kisallioppiminen.fi
  * Branches:
    * **Master**: Production - live at http://beta.kisallioppiminen.fi/
* Original "Kisallioppiminen.fi" 
  * https://github.com/kisallioppiminen/kisallioppiminen.github.io
  * Branches
    * **Master**: Production - live at http://kisallioppiminen.fi/
 
## 2. Instructions

### Making a production branch

1. Go to your local dev-frontend repository
2. Add a new remote pointing to [production frontend](https://github.com/OhtuKisalli/beta.kisallioppiminen.fi)

  ```
juhapekm@dhcp-asv-114:~/Git_projects/OhtuProjekti/ohtukisalli.github.io$ 
>git remote -v
origin	git@github.com:OhtuKisalli/dev-frontend.git (fetch)
origin	git@github.com:OhtuKisalli/dev-frontend.git (push)
juhapekm@dhcp-asv-114:~/Git_projects/OhtuProjekti/ohtukisalli.github.io$ 
>git remote add prod git@github.com:OhtuKisalli/beta.kisallioppiminen.fi.git
juhapekm@dhcp-asv-114:~/Git_projects/OhtuProjekti/ohtukisalli.github.io$ 
>git remote -v
origin	git@github.com:OhtuKisalli/dev-frontend.git (fetch)
origin	git@github.com:OhtuKisalli/dev-frontend.git (push)
prod	git@github.com:OhtuKisalli/beta.kisallioppiminen.fi.git (fetch)
prod	git@github.com:OhtuKisalli/beta.kisallioppiminen.fi.git (push)
```

3.  Make a local branch for production
  ```
>git branch production
>git checkout production
```

4. Set an upstream branch
  ```
>git branch -u prod/master production
```

5. Now when you are in your local production-branch of dev-frontend
  * `git push` to deploy into production
  * `git push prod master` does exacly the same

6. NOTE! You might have change git configs:
  * `git config --global push.default upstream`
  * alternative use only `git push prod master`