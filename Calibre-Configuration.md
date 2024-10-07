# Installation
These steps require the following: You have Calibre installed and a library already set up for your books. Please seek another guide to the basics of using Calibre if you need assistance.

* Click Preferences, then "Plugins" and "Get New Plugins"
* In the "Filter by name" box type "count"
* Click on "Count Pages" by Grant Drake and click "Install" and agree to any prompts that follow, including restarting Calibre. Details about this plugin can be found here: https://github.com/kiwidude68/calibre_plugins/tree/main/count_pages
* Configure column for page count data exactly as follows:
* Click Preferences, then "Interface" and "Add your own columns". Click on `+` button.
> > > | Field | Value | Comments |
> > > | ----- | ----- | -------- |
> > > | Lookup name: | pages | Mandatory
> > > | Column heading: | Pages | Mandatory
> > > | Column type: | `Integers` | Mandatory
> > > | Formatting: | `{0:,d}` | Mandatory
* Click Preferences, then "Plugins", "User interface action", "Count Pages", "Customize plugin"
* Ensure you see "#pages (Pages)" as a Custom column. For Algorithm you may read [more details here](https://github.com/kiwidude68/calibre_plugins/wiki/Count-Pages#page-count-options). I like using "Custom (Chars Per Page)" with a number between 2300 and 2700, which matches many hardcover books I own.
* Scan a book or two for page count by right clicking and going to the "Count Pages" sub-menu. Update the counts, and verify numbers are appearing in the new column, and that the numbers make sense. Books aren't normally 7 or 83,000 pages long, so if you see strange numbers here, check your Count Pages plugin settings.


# Troubleshooting