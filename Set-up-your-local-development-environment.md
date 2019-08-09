### Download and install git
   * [Download and Install Git](https://git-scm.com/book/en/v2/Getting-Started-Installing-Git) | [Mac](https://git-scm.com/download/mac) | [Windows](https://git-scm.com/download/win)
   * Open up terminal or the console on your computer. Navigate to where you would like to store your code and clone (download) the code from this repository. _Be mindful of spaces._

```
cd <directory where you want to keep your code>
git clone <git url for this repository>
```
 

### Set-up your code editor
1. Get the Atom editor. | [Download](https://atom.io/)
2. Install atom-beautify | [Instructions](http://flight-manual.atom.io/using-atom/sections/atom-packages/)
   * atom-beautify (auto-formats your code)
3. To open projects in atom, launch the app and go to *File>>Open...*

***

We're going to customize the keyboard shortcut for auto-formatting your code so that it is the same for everyone.

1. Go to *Atom>>Keymap...*
2. At the bottom of the keymap.cson file that pops open, change the keymap for 'atom-beautify:beautify-editor' to *cmd-t*.

