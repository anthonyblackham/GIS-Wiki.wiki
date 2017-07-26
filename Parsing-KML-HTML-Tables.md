Copy all rows in description field and paste in online validator such as [this](https://wet-boew.github.io/v4.0-ci/demos/tablevalidator/tablevalidator-en.html) and that will remove all the tags and then paste into notepad++

Mark All Fields:

Go to Search menu > Find... > Select "Mark" Tab. Activate regular expressions. Search for ^<Path> (^ is for line start). Don't forget to check "Bookmark lines" and Press "Mark All"

==> All Rows you want to keep got a Bookmark
Go to Menu "Search - Bookmark - Inverse Bookmark"

==> All Line you want to delete are bookmarked.
Go to Menu "Search - Bookmark - Remove Bookmarked lines"

==> All Bookmarked lines are deleted.

hold ctrl+alt while selecting to select vertical columns to delete sections of data

then you can paste back into a spreadsheet, save that spreadsheet as a csv and then join that to your data and field calculate new fields.