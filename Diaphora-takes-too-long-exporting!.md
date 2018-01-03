Diaphora is entirely written in Python and it makes it a bit slow. Also, Diaphora can make use of the decompiler resulting in better matching functions between databases, but it will make rather slow the export process. The following is a list of tips to make the export process less painful.

# Export only non-IDA generated functions

If you're trying to port your work between different version of the same target, you do not need to port every single function in the original binary but, rather, just the functions you renamed, added comments, etc... When exporting databases for that task be sure to check the option ```"Export only non-IDA generated functions"```. The export process will takes considerably less time.

# Exporting only function summaries

Sometimes, the original database is so big that it can take too long for exporting but, for a reason, we're not interested in instruction level differences. For example: we want to port symbols (function names, comments, type libraries, structures, etc...) from one database to the other and we don't care about seeing what is different in both databases. In such cases, be sure to check the option ```"Do not export instructions and basic blocks"```. It will take considerably less time to export, but still will need to go through each function on the database.

