**personal-access-token GitHub**: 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

When cloning a github repo, main or a branch:

`git clone --single-branch --branch pyannote-praat-integration https://github.com/vanderbilt-data-science/stutter-id.git`

Enter your used ID and then for password enter this TOKEN. 

OR do this:

`git clone https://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@[github.com/vanderbilt-data-science/stutter-id.git](https://nam12.safelinks.protection.outlook.com/?url=https%3A%2F%2Fgithub.com%2Fvanderbilt-data-science%2Fstutter-id.git&data=05%7C02%7Caysu.erdemir.1%40vumc.org%7C876bd12d63bd41b4307008dc444767bb%7Cef57503014244ed8b83c12c533d879ab%7C0%7C0%7C638460320675633827%7CUnknown%7CTWFpbGZsb3d8eyJWIjoiMC4wLjAwMDAiLCJQIjoiV2luMzIiLCJBTiI6Ik1haWwiLCJXVCI6Mn0%3D%7C0%7C%7C%7C&sdata=MgsUohQOJp5Fe70AX3Re0y0pKa%2BIRqj9l7cofJNfisg%3D&reserved=0)`

Make sure to replace `username` with your GitHub username, `personal-access-token` with the token you generated in step 3, and `repo.git` with the name of the repository you want to clone.

`remote: Support for password authentication was removed on August 13, 2021.
remote: Please see https://docs.github.com/get-started/getting-started-with-git/about-remote-repositories#cloning-with-https-urls for information on currently recommended modes of authentication.
fatal: Authentication failed for 'https://github.com/vanderbilt-data-science/stutter-id.git/'`

The error message indicates that the Git repository is hosted on GitHub and you are trying to authenticate using a password, which is no longer supported for GitHub authentication as of August 13, 2021. You will need to use a personal access token (PAT) instead of a password to authenticate with GitHub. Here's how you can create a personal access token and use it to authenticate with GitHub:

1. Go to your GitHub account settings and click on "Developer settings" -> "Personal access tokens" -> "Generate new token".

2. Give your token a descriptive name and select the scopes or permissions you want to grant to the token. For example, if you need to clone a private repository, make sure you select the "repo" scope.

3. Click "Generate token" and copy the token that is displayed. Be sure to save the token in a safe place, as you will not be able to see it again.

4. In your terminal, navigate to the directory where you want to clone the repository.

5. Clone the repository using the HTTPS URL, but replace your GitHub password with the personal access token. For example:

`git clone https://username:@github.com/username/repo.git`