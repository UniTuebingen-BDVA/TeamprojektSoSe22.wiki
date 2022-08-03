## Merge the two projects
While the two projects are now linked to each other, their respective structures are kept as close to the original as possible. I tried to fuse all files which were basically the same (like many of the scripts) together and into a common folder on root level. Some files like UniButton and RNAStructure could be fused together in the future, but would require more time, as they have some notable differences. Also, the css files are kept separately but should be merged later, as intended in the Common Design Issue [#18](https://github.com/UniTuebingen-BDVA/TeamprojektSoSe22/issues/18). <br>
Right now, some of the css files are not working properly for the gaming group, which will be hopefully fixed by them soon.

## Deploy the product
The website can be accessed under the link [https://unituebingen-bdva.github.io/TeamprojektSoSe22/]( https://unituebingen-bdva.github.io/TeamprojektSoSe22/). <br>
Right now, updates have to be made manually, which means you first have to type `npm run build` in your console while in the top level of the project, which generates the production build in the folder `dist`. To deploy, use `npm run deploy`. As this is based on the shell script `deploy.sh`, you need to enter this command in either a shell console, or use git bash. For now, only git bash has been confirmed to work, so we strongly recommend using it. Also note that you should only deploy on production while on the main branch. 
<br> Additionally, you need a SSH key linked to your Github account, which you can generate by following these tutorials:
* [Generating a new SSH key](https://help.github.com/en/github/authenticating-to-github/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent#generating-a-new-ssh-key)
* [Adding your SSH key to the ssh-agent](https://help.github.com/en/github/authenticating-to-github/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent#adding-your-ssh-key-to-the-ssh-agent)
* [Adding a new SSH key to your GitHub account](https://help.github.com/en/github/authenticating-to-github/adding-a-new-ssh-key-to-your-github-account)

Or you can ask Katja for it. :) <br>
Some images doesn't work as intended, and we have no clue why.
    
