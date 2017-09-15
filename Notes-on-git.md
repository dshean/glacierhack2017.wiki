# Some notes on git commands

## Initial setup
1. Use github to fork the [glacierhack2017 repo](https://github.com/dshean/glacierhack2017.git)
2. Click the green clone button on your github fork, copy the url
3. In a terminal, `cd` to the local directory where you store github repos/code (e.g. '~/src') and run the following (substituting the url you just copied):
`git clone https://github.com/*USERNAME*/glacierhack2017.git`
4. Add the original repo as upstream:
`git remote add upstream https://github.com/dshean/glacierhack2017.git`

## To add a new file or make a change to an existing file
1. Pull the latest version of the upstream repo:
`git pull upstream master`
2. Edit and save the file using your favorite text editor or IDE.
3. Add the new or modified file:
`git add newfile.py`
4. Commit your change, with a message:
`git commit -m 'Added newfile.py'`
5. Push to your forked repo (origin)
`git push`
6. Now on github, create a pull request to integrate your awesome changes to the upstream repo

## Notes
- This is a simplified version of the ideal workflow.  Check out some resources on creating and merging local branches.