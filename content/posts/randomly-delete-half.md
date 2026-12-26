+++
title = "Randomly delete half of all your files with Thanos"
date = 2026-03-02
updated = 2026-12-25

[extra]
repo_view = true
+++

# Overview

The other day, I figured it would be cool to randomly delete half of all my computer files. So I wrote a program that helps me do that! It's called [thanos](https://github.com/massivebird/thanos), named after the [purple McDonalds mascot](https://en.wikipedia.org/wiki/Grimace_(character)) mentioned frequently in the Bible. I leave the fate of my `/boot/loader/` to Him.

By default, `thanos` randomly selects 50% of your files and prints their absolute paths. You can pipe this output into another command to read/modify/delete the selected files.

```sh
# Deletes 50% of the files on your computer.
# WARNING!!!! DO NOT RUN THIS LMAO
$ thanos | xargs rm
#        ^
#        Executes the `rm` command for each file.
```

<!-- > Having intrusive thoughts? What if you accidentally clone my project, then copy-paste the above in your terminal? -->
<!-- > That would be crazy. But also really funny. Why would you ever do that? You're itching to do it. -->

I chose this design for several reasons:

+ __Flexibility__: You can pipe the output into anything you want! `vim`, `mv`, `rm`, I don't ask questions.
+ __Customization__: `thanos` features a suite of options specialized for file selection, such as percentage-based or value-based selections, recursive depth limits, and various file filtering options.
+ __Safety__: `thanos` itself does not delete files! File modifications must be performed by piping output into another command. This prevents users from accidentally Thanos-snapping their system.

## More examples

```sh
# Randomly delete a single file on your computer.
$ thanos -n1 | rm
```

```sh
# Randomly print the basename of 32% of your elephant photos.
$ thanos -p32 ~/Pictures/elephants/ | xargs --max-args 1 basename
```
