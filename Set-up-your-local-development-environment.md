### Download and Install Git | [Link](https://git-scm.com/book/en/v2/Getting-Started-Installing-Git) | [Mac](https://git-scm.com/download/mac) | [Windows](https://git-scm.com/download/win)

### Download and Install Node | [Link](https://nodejs.org/en/)

### Get the code for this class
In the following tutorial we will create a `gitroot` directory right inside your home directory where all of your git repositories will live. Then we will clone this repository into gitroot as well as install all of the node packages you will need to run the examples. (Skip any steps you have already done.)

   * Open up terminal or the console on your computer.
   * Create a directory called gitroot and change directory into it

```
mkdir gitroot 
cd gitroot
```
   * Clone the repository for this class into gitroot. A new directory for this repo will be created. Go in it.

```
git clone <git url for this repository>
cd collective-play-f19 
```
   * Install node packages you will need as specified in package.json.

```
npm install 
```
   * **Do not edit** the code in this repository. This is example code I am providing. Editing this code directly will make it difficult for you to receive updates to the code. You need to create a separate repository for your code.

### Try running one of the examples
   * Open up terminal again

```
cd ~/gitroot/collective-play-f19
cd <into one of the sub-folders>
cd <into another level of sub-folder>
```
   * To see what files are inside. (ls means list).

```
ls 
```
   * Do you see something called `server.js`? Run it!

```
node server.js 
```
   * In Terminal, you should see `Server listening at port:  8000`
   * Open up a browser and visit `localhost:8000`. What do you see?

### Setting up your own code
   * Create a directory inside `gitroot` for your own code
   * Copy over `package.json` from `collective-play-f19`
   * Open up terminal and install the node modules for your code.

```
cd <into your newly created directory>
npm install
```
   * If you would like to push your code up to github.com as well, [follow these instructions](https://help.github.com/en/articles/adding-an-existing-project-to-github-using-the-command-line)

### Set-up your code editor
1. Get the Atom editor. | [Download](https://atom.io/)
2. Install atom-beautify | [Instructions](http://flight-manual.atom.io/using-atom/sections/atom-packages/)
   * atom-beautify (auto-formats your code)
3. To open projects in Atom, launch the app and go to *File>>Open...*
   * Add the entire repository as a folder in Atom

***

We're going to customize the keyboard shortcut for auto-formatting your code so that it is the same for everyone.

1. Go to *Atom>>Keymap...*
2. At the bottom of the keymap.cson file that pops open, change the keymap for 'atom-beautify:beautify-editor' to *cmd-t*.

