

# git

Just for kicks, here is how the github project was populated from a local directory of bits generated from android studio.

```
$  git init
$  git add .
$  git remote add origin git@github.com:oommoo/avrref.git
$  git status
$  git commit -m "Initial version with blank activity" 
$  git branch -M main
$  git push -u origin main

```
After adding a README file, this was required to refresh my local repository . . . 

```
bancroft@farmres:~/src/avrref$ git pull
Warning: Permanently added the RSA host key for IP address '140.82.114.4' to the list of known hosts.
remote: Enumerating objects: 4, done.
remote: Counting objects: 100% (4/4), done.
remote: Compressing objects: 100% (3/3), done.
remote: Total 3 (delta 1), reused 0 (delta 0), pack-reused 0
Unpacking objects: 100% (3/3), 918 bytes | 918.00 KiB/s, done.
From github.com:oommoo/avrref
   c45d334..6af1baa  main       -> origin/main
Updating c45d334..6af1baa
Fast-forward
 README.md | 13 +++++++++++++
 1 file changed, 13 insertions(+)
 create mode 100644 README.md


```


# languages

## java

What JDK do you have installed?

To start off, we can go wide and experiment with multiple versions
then, if it matters, we can standardize

```
bancroft@farmres:~/src/avrref$ java -version
openjdk version "11.0.11" 2021-04-20
OpenJDK Runtime Environment (build 11.0.11+9-Ubuntu-0ubuntu2.20.04)
OpenJDK 64-Bit Server VM (build 11.0.11+9-Ubuntu-0ubuntu2.20.04, mixed mode, sharing)
```
In the discord channel, Dean indicated that he is going to try _ Oracle OpenJDK 17.0_ . . . 

# Unity Game/App Engine

Unity was choosen for it's native Augmented Reality Core Functionality. The Unity SDK is easily [installed](https://docs.unity3d.com/Manual/GettingStartedInstallingUnity.html) via Unity Hub and the associated Android and iOS modules. Also of note setting up Unity was a process of setting up Unity Hub and then installing the 
appropriate modules in the Unity Editor. Checkout this [Adding modules to the Unity Editor](https://docs.unity3d.com/Manual/GettingStartedAddingEditorComponents.html) Documentation Page.



