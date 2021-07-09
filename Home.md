# Universal Variability Language Documentation

## Introduction

This wiki aims to be a comprehensive guide for the understanding and usage of Universal Variability Language (UVL). A description of the structure and syntax of the language will be given, with further explanations and examples.

```
imports
    FileSystem as fs
features
    Server { abstract }
        mandatory
            FileSystem
                or // with cardinality : [1..*]
                    NTFS
                    APFS
                    EXT4
            OperatingSystem { abstract }
                alternative
                    Windows
                    macOS
                    Debian
        optional
            Logging {
            default ,
            log_level " warn " // Feature Attribute
        }
constraints
    Windows => NTFS
    macOS => APFS
```

This UVL file defines the model represented by this diagram:

![FM](https://i.imgur.com/xrcRGLv.png)

Which is goind to be used as an example during the documentation.

## Indentation and blocks.

As the example shows, the language presents a Python-like indentation structure. We are using **tabs** (preceded by a line break) to define a new indentation block. If we look at the "features" word, we can see the feature "Server" following it with a line break and a tab, which is the start of a new indentation block. After this, there is a new indentation block consisting of both the words "mandatory" and "optional" as they are followed by the same previous word in the same indentation level.

A UVL file will consist of three main blocks: **imports**, **features** and **constraints**. Each one has to be opened with its respective word in the first indentation level (with no preceding tabs). Each block is optional but they have to be disposed in this order.

## Features

Features block is the core part of the UVL file as it defines the features and its relations, while also being the one with the most complex grammar.

As it has been mentioned before, we will open this block with the word **features**. An only root feature will follow