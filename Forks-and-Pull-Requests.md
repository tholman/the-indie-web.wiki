#### Making a pull request

Let's say you've made some changes and you want to see them on the site.

1. Fork [tholman/inspiring-online](https://github.com/tholman/inspiring-online)
1. Commit your changes to the fork
2. Push your changes
3. Make a pull request from your fork's repository page or within a GitHub app
4. Type up an explanation of what you've done and what issue(s) it solves
5. Listen and respond to the questions and suggestions of others. **Remember**: This is an _open source_ site; everyone gets a say.
6. Hopefully, get your pull request merged!

#### Keeping your fork up to date

Let's say someone's made changes to the site or one of your pull requests has been merged. You probably want that code on your fork, right?

The first thing you need to do (you only need to do this once) is establishing the main repository as a remote for your fork.

```
git remote add upstream https://github.com/tholman/inspiring-online.git
```

You can substitute `upstream` for whatever you want to call the remote.

Then, you want to get the code from the remote:

```
git fetch upstream
```

(If you used something other than `upstream` make sure you use that.)

Lastly, you want to pull that code into your forked repository. This is the point where it's important you have any changes you may have made committed or stowed because there could be merge conflicts.

```
git pull upstream gh-pages
```

(Again, use the name you set the remote to if you didn't use `upstream`.)

You can then make changes to the newest code. Or, more likely, you want to put the new code into your remote forked repository:

```
git push
```

And there you go! From now on, if you want to pull changes from the main repository into your forked one you just need to type:

```
git fetch upstream
git pull upstream gh-pages
git push
```

or (if you want to get really fancy)

```bash
git fetch upstream && git pull upstream gh-pages && git push
```

(You remember what to do with `upstream`, right?)

#### Showing changes on a fork

If you've made some big changes to the site and you want to show everyone what you've done before it gets merged you can push your changes and view it on your fork. The link for this would be:

```
username.github.io/inspiring-online
```

(Replacing `username` with your username, of course.)

If you go view your fork right now you'll see something that looks almost nothing like the actual site. This is because of the way assets are linked and the way GitHub Pages works. To overcome this, you need to go into `_config.yml`.

Turn:

```
baseurl: '/'
```

Into:

```
baseurl: '/inspiring-online/'
```

This will make all of the assets link properly and you can then correctly view and show off your changes on your fork. The only thing you need to remember is to change it back to `baseurl: '/'` before creating/merging a pull request.