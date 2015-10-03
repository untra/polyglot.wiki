# Github Pages Support
By default github prevents [jekyll blogs from using plugins](https://help.github.com/articles/using-jekyll-with-pages/#configuration-overrides). This is done intentionally to prevent something malicious code from being executed on github servers. It makes using Polyglot (and other jekyll plugins) just a teensy-bit harder- but it's still doable and easy.

## Building `_site/` to gh-pages
Instead of hosting your Jekyll blogging engine on github, you can build your jekyll website on a seperate branch and push the contents to your `gh-pages` branch.

Do this by maintaining your Jekyll content on a separate branch, and only committing the `_site/` folder to your gh-pages branch. Because these are just static html pages in folders, github will host them like any other [gh-pages](https://pages.github.com/) website.

## Automate it!

This process is helped tremendously with a simple build script that will build your website and commit it to your gh-pages. [Here's one](http://www.jokecamp.com/blog/Simple-jekyll-deployment-with-a-shell-script-and-github/). [Here's another](https://gist.github.com/cobyism/4730490). Here's mine:
```bash
# publi.sh
# change the branch names appropriately
git checkout site
rm -rf _site/
jekyll build
git add --all
git commit -m "`date`"
git push origin site
git subtree push --prefix  _site/ origin gh-pages
```