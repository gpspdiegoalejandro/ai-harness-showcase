# Field notes

**English** · [Português](./field-notes.pt-BR.md)

Three defects found while using the harness. All three were in the guards, the part meant to prevent defects.

## One flag blocked the safe command

**What happened.** After a merge, the agent tried to delete the merged branch with `git branch -d`. The guard refused it as destructive.

**Why.** The rule targeted `git branch -D`, which forces the deletion of an unmerged branch. Its pattern ignored case, so it also matched `-d`, the safe form that Git itself refuses to run on an unmerged branch.

**What changed.** The rule became case-sensitive, and both forms were tested: the safe one passes, the forced one is still denied.

**Lesson.** A guard needs tests for what it must allow. A false alarm teaches people to work around the guard.

## A green build recorded as red

**What happened.** Complete, successful test runs were recorded as failures.

**Why.** The guard searched the output for words such as "fail" near "test". An ordinary application log line contained both, inside the names of test data.

**What changed.** First, each failure marker had to match the form its tool prints. Later, the verdict stopped depending on that search: a red comes from the exit code, and a green also needs the test runner's own success summary. A run that exits cleanly without that summary is reported as unreadable and earns no credit.

**Lesson.** Text meant for people is weak evidence. When the evidence is not clear, "I don't know" has to be a valid answer.

## The guard that depended on the current folder

**What happened.** The guards worked from the workspace root and crashed when a session started inside one of the project's repositories.

**Why.** The assistant found the hook configuration by walking up the folders, but the script's relative path was resolved from the session's folder.

**What changed.** The commands were anchored to the folder that holds the configuration, and the fix was confirmed in a live session.

**Lesson.** Testing the logic is not enough. The point where the host calls the guard is part of the guard.
