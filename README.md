# Merge Conflict Practice

A practice repository for learning how to resolve a merge conflict in a GitHub pull request using the web conflict editor.

This repository contains one file, `languages.txt`. You will create a conflict by changing the same line on two different branches, then follow the guide to resolve it.

## Prerequisites

You will need:
- A GitHub account
- A copy of this repository (click **Use this template**, then **Create a new repository**)

Complete every step in **your copy**, not in this template.

## Creating the conflict

1. Create a branch named `new-language-1` from `main`.
2. On that branch, open `languages.txt` and add an entry below line 8 (for example, `4. JavaScript`).
3. Commit the change directly to `new-language-1`. **Do not** merge the pull request yet.
4. Return to `main` and create a second branch named `new-language-2`.
5. On that branch, open `languages.txt` and add a **different** entry below line 8 (for example, `4. C#`).
6. Commit the change directly to `new-language-2`.
7. Open a pull request for `new-language-1` and merge it into `main`.
8. Open a pull request for `new-language-2`.

GitHub will report that `new-language-2` has conflicts (If you don't see the conflict warning, refresh the page after a few seconds). Both branches add different content at the same place in the file, and Git cannot automatically choose one.

## Resolving the conflict

Follow the guide, starting at "Opening the Conflicting Pull Request."

## Starting over

If something goes wrong, delete your copy of the repository and create a new one from this template.
