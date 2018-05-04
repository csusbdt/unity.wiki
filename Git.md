## How to use Unity with Git

If not already installed, install [Git LFS](https://git-lfs.github.com/).

To check if Git LFS is installed, run the following (from Git Bash if on Windows).

~~~
git lfs
~~~

For the Unity project you want to put under Git version control, do the following.

* Create a new or open an existing Unity project in the Unity editor.
* From the menu, select __Edit ... Project Settings ... Editor__.
* Set the _Version Control Mode_ to __Visible Meta Files__.
* Set the _Asset Serialization Mode_ to __Force Text__.
