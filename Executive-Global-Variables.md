# Variables available to many of the entry points
The following global variables are set up by the executive before calling any of the entry points lonrou(), sttrou(), stsrou(), lofrou(), orhuprou():

* int usrnum; the user number for the communications channel.
* struct user *usrptr; points to that channel’s "user" struct (see MAJORBBS.H). For example, usrptr->baud is his baud rate, usrptr->substt is his substate, etc.
* struct extusr *extptr; points to extendable in-memory data for the channel. (For upward compatibility, new in-
fields will be added here, and not to the user[] array.)
* struct usracc *usaptr; points to that channel’s "usracc" struct (see page 158). For example, usaptr->userid is his
User-ID, usaptr->usrpho is his phone number. This information is stored in a database.

