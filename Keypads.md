# Keypads

![Keypad](images/items/19273_keypadnondynamic.png)

A Keypad locks a [defence](Defences) behind a 4-digit code. It needs a Motor on the defence first. There are two items, the **Keypad** and the **Advanced Keypad**; on a defence they work the same.

## Fitting a keypad

1. Fit a Motor to the defence (see [Defences](Defences)).
2. Stand at the defence's back, hold the Keypad and hold `F` for about 6 seconds (shortened by the [Construction skill](Skills)). The keypad is used up.
3. The keypad screen opens in setup mode (*Set a 4 digit passcode for this defence*). Enter four digits and press `>`.

Leaving the code at `0000` keeps it unset: the next person to use the keypad is asked to set one. Set a real code before you leave.

## Using it

Press `F` on the defence. Type the code and press `>`: the defence swings open or shut, like a door with a Motor but no keypad. A wrong code says *Incorrect passcode*.

The screen has 12 buttons: the digits, `C` (delete the last digit) and `>` (enter). You can click them with the mouse, or use the numpad digits, `Backspace` and `Enter`. `Escape` closes it.

You cannot guess quickly. After a wrong code you must wait 2 seconds before the next try, and every fifth wrong code makes that wait 4 seconds longer than before. A correct code resets the wait.

Taking the defence down with a Crowbar from the back removes the motor and the keypad with it.

## Crafting

Both are made at a [Workbench](Workbench) with a Screwdriver. The Advanced Keypad is an I/O Unit plus a Power Supply; an I/O Unit is a Mobile Phone plus a Keypad.

## Other keypads

- A keypad can also be fitted to the door of a walk-in vehicle; see [Repairing & Locks](Repairing-and-Locks).
- Some doors in the world, such as those at Area 69, have their own keypads and codes; see [Code Hunt & Puzzles](Code-Hunt-and-Puzzles). A Hack Interface held at one of them tries random codes for 10 seconds: 40% of the time the right code goes in, otherwise it sparks, costing 5 health and a 3-second knockout. The Hack Interface does not work on keypads you fitted.
