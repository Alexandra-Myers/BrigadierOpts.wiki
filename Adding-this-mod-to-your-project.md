As it is currently, you need a few prerequisites:
1. A pre-built jar for the mod.
2. A libs folder inside of your project directory.

***

# Adding a flatDir to your gradle repositories

This one is fairly simple, and most should already know how to do this, but I am providing how to anyways.

## Code

```groovy
repositories {
    flatDir {
        dirs 'libs'
    }
}
```

***

# Adding the mod to your buildscript

* First, you need to move the pre-built mod jar and move it into your libs folder. Since this version is too unstable to give any kind of release, you need to fork this and build it yourself. The file should just be named BrigadierOpts.
* Once that is out of the way, add the following to your dependencies:
```groovy
implementation(fg.deobf('ivorius.brigadieropts:BrigadierOpts:1.0.0-1.16.5'));
```