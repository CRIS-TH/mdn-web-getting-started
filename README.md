# MDN Getting Started with the Web Tutorial

Create and test a working webpage by following the [Getting Started with the Web](https://developer.mozilla.org/en-US/docs/Learn_web_development/Getting_started/Your_first_website) series as our tutorial.

## Instructions

Follow each step in the tutorial to create your website files as a **feature**.
There is a screenshot image at the bottom of each step in the tutorials.
Your webpage should look exactly like that after each step.

In the articles, they use a `web-projects/first-website` directory for the files. Do not use this directory name.
Instead use the **repository directory you will clone** in your `~/work/repos` directory.

For each step add a feature:

* Study the article.
* Edit (or copy) the files needed in your repository.
* Use the git commands provided to `commit` and `push` your changes

### Clone the repository

In this repository on Github, click the green code button and select the SSH tab. Copy that repository URL.

Next, open your terminal, and go to your `~/work/repos` directory. Replace `<repository URL>` in the code below with the URL you copied. Go into the cloned directory and open it with VS Code.

Lines starting with `#` are comments. They are messages for the user and ignored by the shell.

Run these commands:

```bash
# create directory to contain git repositories
mkdir ~/work/repos

# change to that directory
cd ~/work/repos

# clone the remote (github.com) repository into your local directory
git clone <repository URL>

# change into that repository directory
cd <cloned directory>

# open the current directory in VS code
code .
```

1. [HTML: Creating the content](https://developer.mozilla.org/en-US/docs/Learn_web_development/Getting_started/Your_first_website/Creating_the_content)

   Create a feature branch named `html`. You can name the feature branch whatever you want, but use something descriptive.

```bash
git checkout -b html
```

   Download the [`firefox-icon.png`](https://mdn.github.io/beginner-html-site-scripted/images/firefox-icon.png) from the finished example and move it into the `images/` directory.

   Test it by double clicking the `.html` file in your repository directory. Your webpage should contain a title and the image.

```bash
git status
# look for any untracked or modified files or directories; add those changes
git add index.html images/
git commit -m 'created webpage with title and logo image'

# go back to your main branch and merge the feature branch
git checkout main
# if the `main` branch does not exist, try `git checkout master`
git merge html

# push the changes to Github
git push
```
   
2. [CSS: Styling the content](https://developer.mozilla.org/en-US/docs/Learn_web_development/Getting_started/Your_first_website/Styling_the_content)

If you are doing this tutorial alone, the `git pull` might be an uneeded step, but if you are working with another person or switching between computers to do your work, the `git pull` is needed to retreive the changes that were pushed.

```bash
# pull any changes that were pushed to your repository
git pull
```

Resolve any conflicts if there were any (hopfully not). If so, see your teacher or find a good "resolving git conflicts" tutorial.

Create a feature branch.

```bash
git checkout -b css
```

Make changes from following the tutorial.

```bash
git status
# look for any untracked or modified files or directories; add those changes
git add index.html styles/
git commit -m 'added webpage style'

# go back to your main branch and merge the feature branch
git checkout main  # or `master`
git merge css

# push the changes to Github
git push
```

3. [JavaScript: Adding interactivity](https://developer.mozilla.org/en-US/docs/Learn_web_development/Getting_started/Your_first_website/Adding_interactivity)

```bash
# pull any changes that were pushed to your repository
git pull

# create new branch
git checkout -b javascript
```

Make changes from following the tutorial.

```bash
git status
# look for any untracked or modified files or directories; add those changes
git add index.html scripts/
git commit -m 'added webpage interactivity'

# go back to your main branch and merge the feature branch
git checkout main  # or `master`
git merge javascript

# push the changes to Github
git push
```

## Turn In

There needs to be at least one commit for each step. If this is a group excercise, each team member must have done at least one commit and push.

### Finished Example

When step 4 is complete, your website should look and behave exactly like
[their live example](https://mdn.github.io/beginner-html-site-scripted/).
