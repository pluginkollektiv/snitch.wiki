Language: [[en|en Hooks]], [[de|de Hooks]]

Hooks allow the user to extend the functionality of a WordPress plugin. The following hooks are deposited in *Snitch* and can be addressed or controlled via code:

### snitch_cleanup_items
Controls the number of entries to be kept in the *Snitch* log. The daily clearing process considers this number when deleting old data.

*Type: Integer*

### snitch_inspect_request_hosts
Hosts to block from the user blacklist. Values are read and matched when checking the outgoing connections.

*Type: Array*

### snitch_inspect_request_files
Files to block from the user blacklist. The values are read in and checked when the outgoing connections are checked.

*Type: Array*

### snitch_inspect_request_insert_post
Currently *blocked* connection with their properties (URL, status code, host, file, line, source, state=BLOCKED, POST data) which is stored as a *Snitch* entry.

*Type: Array*

### snitch_log_response_insert_post
Current *assigned* connection with their properties (URL, status code, execution time, host, file, line, source, status=AUTHORIZED, POST data) which is stored as a *Snitch* entry.

*Type: Array*

***

# Jumping marks
* [[Functions|en Functions]]
* [[Hooks|en Hooks]]
* [[Installation|en Installation]]
* [[Notes|en Notes]]
* [[FAQ|en FAQ]]
* [[Donate|en Donate]]
* [[Changelog|en Changelog]]