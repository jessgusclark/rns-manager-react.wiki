Welcome to the rns-manager-react wiki!

## To deploy to github pages at manager.developerjesse.com

Check out the `deploy-scripts` branch, `rebase` the new commits from `develop`, then `deploy` will run the `predeploy` script that builds a testnet version in the `/build` folder and then pushes it to `origin` with the `gh-pages` branch:

```
git checkout deploy-scripts
git rebase develop
git deploy
```

Reference: https://blog.usejournal.com/how-to-deploy-your-react-app-into-github-pages-b2c96292b18e