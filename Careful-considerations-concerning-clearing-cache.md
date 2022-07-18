The script modifies some script files of Firefox within the `omni.ja` and `browser/omni.ja` archives.
Firefox uses a script cache for these files, the so-called “startup cache”.
Every Firefox profile has its own startup cache.
If the startup cache is never cleared, the changes that the script makes will never be applied.

The detailed [Super User][super-user] answer talks about the different ways that the startup cache can be cleared:

1. If Firefox starts in an environment with the `MOZ_PURGE_CACHES` env flag set (to `1`), then the cache will be cleared.
2. If Firefox starts with the `-purgecaches` option, the cache will be cleared.
3. If Firefox starts while an (empty) file called `.purgecaches` is in the `…/browser` directory, the cache belonging to `…/browser/omni.ja` will be cleared. If Firefox starts while such a file in the parent directory, the cache belonging to the parent `omni.ja` will be cleared.
4. The startup cache can be cleared manually by deleting various `/home/⟨user⟩/.cache/mozilla/firefox/⟨profileID⟩.⟨profileType⟩/startupCache` directories.

The first three approaches are all equivalent, but _which_ approach is better than another depends on how Firefox is executed, e.g. from terminal vs. from clicking an icon.

The current version of the script automatically attempts approaches 3 and 4.
If any one approach fails, the other still serves as a fallback.
If, say, the user’s `.cache` directory could not be found, then, at least, Firefox clears the cache at the next startup, but maybe not on subsequent runs.
If both approaches fail, you’ll need to use one of the above approaches manually.

## When reporting issues, be aware of how, if, why, and when the cache is cleared

What the script attempts to do sounds complicated, but it’s difficult to find the optimal approach here.
**When reporting bugs, please be aware of this cache mechanism:**

1. Check if the startup cache in `~/.cache/mozilla/firefox/⟨yourProfile⟩` is being cleared when the script is finished. There should no longer be a directory called `startupCache`.
2. Check if a file called `.purgecaches` is created by the script in the `browser` directory of your Firefox install path.

## History

In the past, the script did none of these approaches.
Instead, the user was told to add the `-purgecaches` option manually in their `.desktop` file of Firefox or run `firefox -purgecaches` in the terminal.

But [Issue #1][issue-1] revealed that the `.desktop` file possibly needed to be edited again after every update.
Since then, approach 3 is used by the script: a `.purgecaches` file is created in the `…/browser` directory.
Finding the `.desktop` file automatically is difficult to pull off in a platform-independent and fast manner.

But then, [Issue #8][issue-8] revealed two things:

1. While fixing Issue #1, I was concerned with what would happen, if the script would be executed twice in a row. In order to avoid changing the script files _twice_, and possibly replacing the wrong things, I checked if the `.purgecaches` file was still there. Firefox is supposed to remove this file as it clears the cache. If the file is still there, it would mean that the replacement likely has already occurred, and Firefox needed to be started before the script could be run again. This was flawed for two reasons:
   1. Not every Firefox installation has write access to the `…/browser` directory, so the `.purgecaches` file is not always automatically removed.
   2. The existence of the `.purgecaches` file doesn’t actually tell you anything about which changes have been made.
2. If the `.purgecaches` file is there, Firefox only clears the startup cache of the _currently used_ profile on startup. It doesn’t necessarily clear other profiles’ caches on subsequent runs, especially if the `.purgecaches` file _is_ removed by Firefox.

Since then, the script no longer checks for `.purgecaches`, and approach 4 is used in addition: the script directly deletes the startup cache of all profiles belonging to the current user.


  [super-user]: https://superuser.com/a/1559926/751213
  [issue-1]: https://github.com/SebastianSimon/firefox-selection-fix/issues/1
  [issue-8]: https://github.com/SebastianSimon/firefox-selection-fix/issues/8