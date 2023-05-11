## Network tab in Chrome devtools:

When testing a website, the network tab can be helpful in debugging its behavior.

To open the devtools, press `F12` from Chrome and you get the following:

![image](https://user-images.githubusercontent.com/31577366/159289203-f26ea92e-78c3-47d0-a0ad-058e47d793a1.png)

From there, you can go to the network tab:

![image](https://user-images.githubusercontent.com/31577366/159289380-57eb452c-6dd1-4345-8636-b8b5c34cbf4b.png)

The network tab shows the http requests that the website performs. You can see a list of the requests, their success status, and even their inputs and the reply from the server:

![image](https://user-images.githubusercontent.com/31577366/159290202-66737c1e-1061-4cf0-9e98-8ed6dfef0fc6.png)

![image](https://user-images.githubusercontent.com/31577366/159290277-72f7ad42-58ed-477d-ac89-dbc493000fc0.png)

![image](https://user-images.githubusercontent.com/31577366/159290393-a73c75e6-5e92-4e67-9fc8-077b36401e38.png)

You can also simulate a slow connection by changing the throttling options:

![Dibujo (2)](https://user-images.githubusercontent.com/31577366/159291052-cf221f8b-444c-4bd9-9a77-17e35a9b37c7.png)

You can choose several speeds and even offline to see how your site behaves when internet goes down.

(**note**: this configuration is only on your current tab so you don't need to change it if you close Chrome)

## Commit code inside a container without typing your password every time

In linux, git uses a file called [.netrc](https://www.gnu.org/software/inetutils/manual/html_node/The-_002enetrc-file.html) to automaitcally check credentials. If you don't have the file, it will ask your username and password every time you pull or push to a repo.

The file has to look something like this:

```bash
machine github.com login {USER} password {PAT}
``` 

This file is located in the home folder. Which, in a container with no home, is `/root/`.

THerefore, if you are opening a container and plan to use git to pull, commit, push, and so on, a way to not have to input the username and PAT every time is as follows:

1. Create a new PAT from github
2. Create a new file in your computer
3. Fill this file with the information of `.netrc` as explained above, using your PAT
4. Add this when creating the container:
```bash
--mount type=bind,source=/path/to/the/file,target=/root/.netrc
```

And now you can pull and push in your container without putting the password every time.

For security you shouldn't have a PAT in plain text forever. So instead of having one single file with the same PAT and always sharing it with the containers you should create a new one before making the container and then erase it when you remove the container (but then again, I'm not a cop 😉).

## Useful Chrome extensions for Github 

- [Gihub Comment Draft](https://chrome.google.com/webstore/detail/github-comment-draft/nckohkpmnocinomefhgnofbicepplojh/related): automatically saves the content of an issue (the text box is highlighted in blue). If you accidentally close the page, you will find the text there.
- [Refined Github](https://chrome.google.com/webstore/detail/refined-github/hlepfoohegkhhmjieoechaddaejaokhf): shows tabs and spaces in code (useful for Github Actions for example).
- [MathJax 3 Plugin for Github](https://chrome.google.com/webstore/detail/mathjax-3-plugin-for-gith/peoghobgdhejhcmgoppjpjcidngdfkod/related): to render latex equations.


## Make Diagrams in Github Markdown

Github recently added support for [mermaid](https://mermaid-js.github.io/mermaid/#/), a neat way to make graphics using only text.

This is a very powerful tool that allows you to explain processes visually without embedding an image that is hard to change in the future.

To create a mermaid diagram, you create a code snippet with mermaid syntax, like so:

````
 ```mermaid
  {Mermaid code goes here}
 ```
````

### Example:

There are several types of charts, but the most useful in my opinion is the [sequence diagram](https://mermaid-js.github.io/mermaid/#/./sequenceDiagram).

For example, this is how the robot bazaar website currently gets the list of demos:

Code:

````
```mermaid
sequenceDiagram
participant F as Front End Server
participant B as Back End Server
participant G as Github API
F ->> B: request list of demos
B -->> G: request list of commits in AppsAway/master
G -->> B: info about commits
Note over B: get SHA of latest commit
B -->> G: request file structure of the repo at commit with latest SHA
G -->> B: list of folders at latest commit
Note over B: look for "demos" folder
Note over B: get ID of demos folder
B -->> G: request file structure inside demos using the ID
G -->> B: list of folders inside demos 
B ->> F: list of demos
```
````

Currently mermaid works inside issues and READMEs, [but not wikis](https://github.com/github/docs/issues/15727). So go [here](https://github.com/icub-tech-iit/code/issues/1076) to see the diagram in action.