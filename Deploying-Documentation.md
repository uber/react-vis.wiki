1. Branch `react-vis` if you haven't already done so

1. Build the examples and docs
```bash
cd docs
yarn
cd ../examples/
yarn
cd ../
yarn new-docs
```

1. Checkout the remote `gh-pages` branch 
```bash
git checkout remotes/origin/gh-pages
```

1. Checkout new local branch of `gh-pages`
```bash
git checkout -b gh-pages
```

1. Confirm your changes by running `http-server` or `live-server` or the like

1. Push changes to your branch and make a pull request
```bash
i.e. git push jonsadka gh-pages
```
