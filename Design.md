# Design

* Grab a canvas element
* XHR load a stimulus file in JSON format
  * list name
  * config vars
    * TBD
  * stimulus item list
* For each stimulus item
  * calculate line breaks by adding each word until exceeding max width, then backing off
  * replace each word with hline of word width
  * on each keypress replace next dashed word with the actual word and last visible word with dashes again

TODO: this is just the barest skeleton to remind myself to write up how to do it
