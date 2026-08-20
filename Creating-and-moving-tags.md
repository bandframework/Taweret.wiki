To create a new release tag, follow these steps:

1. Create the new tag: `git tag v1.3.0`
2. Push this tag to the remote repository: `git push origin v1.3.0`


To move an already existing tag to the newest commit on `main`, follow these steps:

1. Move the existing tag to the newest commit: `git tag -f v1.3.0`
2. Push the change to the remote repository: `git push origin v1.3.0 --force`