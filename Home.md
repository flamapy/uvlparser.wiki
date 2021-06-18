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

The first indentation block will be used to specify the following features and constraints blocks. Both will be explained in detail in the next points. Feature block will declare every feature in the model and its relationships. Constraint block will specify constraints with propositional formulas, allowing negation, conjunction, disjunction, implication and equivalence.

## Syntax

### Features

Features are named starting by a letter, optionally followed by other letters, digits, or underscores. Feature names are supposed to be unique to avoid name referencing conflicts.

Then, in order to specify obligatority and cardinality, we will use this set of keywords:

**mandatory**: The features included in the following indentation block are obligatory as long as its parent is valued as true.

**optional**: The features included in the following indentation block require its parent to be active, but are not mandatory.

**alternative**: This represents a [1..1] cardinality. Only one of the block's features can be enabled if the parent feature is active.

**or**: This represents a [1..n] cardinality. At least one of the block's features can be enabled if the parent feature is active.

Last two keywords represent commonly used cardinalities. However, any [a..b] or [b] cardinality can be expressed. This block is equivalent to the one showed in the previous example:

```
FileSystem
    [1..*]
        NTFS
        APFS
        EXT4
```

If we wanted our system to have two file systems at most, we could:

```
FileSystem
    [1..2]
        NTFS
        APFS
        EXT4
```