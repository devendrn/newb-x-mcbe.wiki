You can fork this repository and use it as a base for your variant.
For this you need a basic understanding of Git and GitHub.

- GitHub basics: https://docs.github.com/en/get-started/start-your-journey
- Git basics: https://githowto.com/git_basics (Recommended at least: Lessons 1-9, 40)

## Creating a fork

You can create a fork, by clicking the ["Fork" button](https://github.com/devendrn/newb-x-mcbe/fork).

Clone your forked repository to your machine.
```sh
git clone <your_fork_link>
```

## Setup git credentials

It would be better for you to commit changes from your local machine using `git`. 
For that, you will have to use a token as password for authenticating with GitHub.
You can generate a general token [here](https://github.com/settings/tokens).
You will be required to use it later when running `git push`, so store it somewhere (eg. in a `.txt` file).

> [!WARNING]
> A token key is a sensitive information. Please store it securely. 

Git doesn't know who you are. You need to setup your username and email first. To do that, run:
```sh
git config --global user.name "Your Name"
git config --global user.email "your_email@whatever.com"
```
Use your GitHub username and the email you used to sign up for GitHub

## Uploading changes

After making necessary changes and testing shader locally, you can now upload the changes to your GitHub repository.

Check the changes by running:
```sh
git status
```
It will show you a list of all files you have changed. 
Use `git diff <file_name>` to see all changes you made inside a file.

Stage all changes by using:
```sh
git add .
```
If you want to stage only some files, use `git add <file_name> <some_other_file>`.

Run `git status` again to see all files staged for commit. When you make a commit, only these changes (green ones) will be added.

Now make a commit:
```sh
git commit -m "Title about your changes: eg. Increased fog intensity"
```

You can push the commit to GitHub now:
```sh
git push
```
It will ask for authentication.
Use your GitHub username as username, and use the generated token as password. 

> [!NOTE]
> Don't use your actual GitHub password. You have to copy-paste the token you generated instead.

## Using GH Actions to build pack

> [!NOTE]
> If you want GitHub to be able to build your shader pack, go to "Repository settings > Actions" and check an "allow actions" option.

To run builder:
- Go to "Actions > build".
- Click the button called "Run workflow".
- Provide a version number of your choice, and press "Run". 

It may take a minute or two to finish.
You can find the final pack files under artifacts section of that workflow run.
If the workflow fails, you can check log to see the error.