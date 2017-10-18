# Introduction #

This page has a brief summary of each of the current CO<sub>2</sub> modules.

# Modules #

  * [[SQLMapper]] - send any request in Burp to this tool to get a SQLMap string you can paste to the command line.
  * [[Laudanum]] - Web shell module but is currently in the process of a rewrite.
  * [[UserGenerator]] - can be used to combine census (for surnames) and SSN (for first names) data to generate username lists that bubble names that statistically occur more frequently to the top of the list (e.g. “jsmith” would be the first item if you use just first initial, last name).  The tool has a number of options to generate different formats depending on what’s needed.
  * [[NameMangler]] - can be used to generate user names given some known users.  Useful when the username format is unknown.
  * [[CeWLer]] - a custom wordlist generator inspired by the legendary CeWL tool written by digininja (see http://www.digininja.org/projects/cewl.php)
  * [[Masher]] - given a word list and a password specification, Masher will generate an Intruder payload using permutations and variations of the words in the word list.
  * [[BasicAuther]] - Given a list of usernames and a list of passwords it will output proper BasicAuth strings that can then be dropped into Intruder.
