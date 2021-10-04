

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
In the discord channel, Dean indicated that `e is going to try _ Oracle OpenJDK 17.0_ . . . 


