## Introduction
From time to time we run out of storage on Oak, and need to clean up space quickly. This guide is to help you clear out the most space with the least effort.

It’s often possible to cut down 50%+ of your storage usage by finding and deleting just a few large, redundant files. I've found the best interface for this is getting to view the total storage by folder, then looking in large folders to drill down to where the most data usage is coming from. 

In principle this can be accomplished using `du -h`, but on Sherlock this often runs quite slowly and can be cumbersome to use on many folders. Here I've outlined two solutions for how to pre-calculate the disk usage of all your folders in one long-running step so that you can then interactively review the disk usage report without having to wait for lots of space calculations.

## Solution for those without too many files
For most people, I recommend using ncdu. I’ve put a copy of the executable in $OAK/share/disk_usage or you can download from the website. You can run it as “ncdu [directory]“, and it will scan all the files in the directory and pop up an interface to browse disk usage + file counts interactively. In the interactive window, press “?” to see the full set of browsing options available (notably press ‘c’ to show file counts). You can also run ncdu non-interactively, saving the results to a file for viewing at a later time (see “ncdu --help”).

## Solution for those with tons of files
For people with millions of files to scan, I have set up two scripts in $OAK/share/disk_usage. 

First run, scan the files in your target directory: (When OAK is functioning well, you can set num_tasks to 50 and scan nearly 2M files per minute. Sometimes scanning can be much slower, but you should still be able to make 1M files per hour)
```sbatch -n [num_tasks] dwalk.sbatch [target_directory]``` 

After the job finishes run “bash view_results.sh [target_directory]“. It will show you a rudimentary shell with basically just cd and ls commands available, but it shows total size and file counts for each directory. It’s a much clunkier interface than ncdu, but when I run with num_tasks set to 50, I can scan nearly 2M files per minute.