## Issues found during game testing:

Here's all the bugs I have found in game testing:

          Go to store button not visible on 1080p resolution.

          Level 3 has a floating white box right before the fall.

          After completing Level 5 you're greeted with an unfinished level black screen.

          Pressing play right after login brings you to an unfinished level (Level 6 presumably).

          Knife rate of fire tied to primary rate of fire.

          If you enter the inventory your equipped items will light up all the items with the same name.

          Thompson has the shotgun range and rate of fire of a shotgun or 870.

          You are able to complete a level after you've died.

          You are able to die after completing a level. (Loads you into the same level.)

          I am unable to scroll down to choose level 5 in level select screen. (Touch screen controls???)

Here's all the balance changes I'd do:

    Increase 870_MCS, Shotgun and RPG rate of fire and damage.

    Reduce the cost of knives.

    Make helmets and vests have different costs.

## Website unit testing.

We used phpunit to make our unit tests easier.
This unit test checked all links, login and registration forms, upload forms.


`php bin/phpunit

Testing Project Test Suite
..........  10 / 10 (100%)

Time: 1.05 seconds, Memory: 22.00MB

OK (10 tests, 33 assertions)`


