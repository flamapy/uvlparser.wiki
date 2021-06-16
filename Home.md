# Universal Variability Language Documentation

## Introduction

This wiki aims to be a comprehensive guide for the understanding and usage of Universal Variability Language (UVL). A description of the structure and syntax of the language will be given, with further explanations and examples.

## Structure

In this point, the structure of the language is going to be described. This includes the nested hierarchy used to describe the models and the feature and constraints expression. The explanations will be supported by the following example of an already UVL defined model:

```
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

Which defines the model represented by this diagram:

![FM](https://i.imgur.com/xrcRGLv.png)

### Nested hierarchy

As the example shows, a Python-like nested hierarchy is used to structure the model tree via indentations. Every feature relationship of the model tree is represented by an indentation block. In the example, coming from System as the root feature, a first indentation block is used to separate the mandatory and optional features. Then, for each one, a level deeper block represents the set of the respective features.

### Features and constraints

The first indentation block will be used to specify the following features and constraints blocks. Both will be explained in detail in the next points. Feature block will declare every feature in the model and its relationships. Constraint block will specify constraints with propositional formulas, representing conjunctions, disjunctions, implications and equivalence.

## Syntax

### Features

