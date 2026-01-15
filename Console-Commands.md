SLT offers a console command with suboptions to give a little extra freedom when running scripts.

If ConsoleUtil Extended is present, SLT installs components which will use that mod's superior custom console features. When not present, a much less functional capture of console output is used.

`slt|sl_triggers <version|list|run "<scriptname>">`

To run the commands you can either use '`slt`' or '`sl_triggers`' if that helps for self-documentation purposes.

- `slt version`
  - displays the SLT mod version
- `slt list`
  - lists the scripts available to run through SLT
- `slt run "<scriptname>"`
  - `"<scriptname>"` must be a valid script from '`slt list`'
  - will run the script, targeting the actor selected in the console, the actor under the crosshairs, or the player, checked in that order