Language: [[en|en Functions]], [[de|de Funktionen]]

Any connection to the "outside" made via the WordPress interface are collected by *Snitch* in the form of a table which is accessible to WordPress administrators. The plugin splits the properties of logged connections into sortable columns.

### Columns with connection data
* **Destination**  
Internet address that has been called from WordPress.

* **File**  
Script file that has initiated the actual connection setup. Snitch places the affected line number after the double point to be able to start the search for the reference. Bonus: *Snitch* tries to assign the affected script file to a theme or plugin.

* **State**  
Current state of the connection: *authorized* or *blocked*. *Snitch* entries can be grouped by state in the selection box above the list.

* **Code**  
Status code which was received as a response when the connection was established. The status code *200* means a successful connection. Incorrect connection attempts are signaled by Snitch using the status code _-1_.

* **Duration**  
Execution duration in seconds. Practical value for locating performance bottlenecks.

* **Time**  
Time of logging.

* **Data**  
If an outgoing connection is provided with POST variables, *Snitch* buffers these values and displays them by clicking on the button.

### Block connections
The *Destination* and *File* columns have a mouseover link to block future connections by pattern:

* _Block this host_
Blocks all connections to selected domain
* _Block this file_
Blocks all connections from the file

After clicking on one of the links, *Snitch* moves the domain or file into the internal blacklist and applies the updated rule to the next communication. By the way, *Snitch* marks all connections within the list in orange if they match the rules of the blacklist. Blocked connections are assigned a slightly red background.

### Release connections
Already rejected or connections that are only marked for blocking in orange-colored columns let their action invert, ie remove the rule from the blacklist again. The execution of this action also takes place via fadeable links. After the click, the column marker changes to green and means: Connection patterns are no longer recorded by the rules.

### Delete connections
*Snitch* entries can be safely deleted via the plugin button *Empty Protocol*. This process has no effect on the functionality of the plugin: Created *Snitch* rules to blocked content (domains or files) remain and are active.

The firewall plugin has an automatic cleanup of the data stock, so that a maximum of 200 entries are kept. In this way the database should be spared. The length of the log can be customized using the plugin filter [[snitch_cleanup_items|en Hooks]].

***

# Jumping marks
* [[Functions|en Functions]]
* [[Hooks|en Hooks]]
* [[Installation|en Installation]]
* [[Notes|en Notes]]
* [[FAQ|en FAQ]]
* [[Donate|en Donate]]
* [[Changelog|en Changelog]]