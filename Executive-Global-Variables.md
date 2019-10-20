# Global variables available to modules
The following global variables are set up by the executive before calling any of the entry points lonrou(), sttrou(), stsrou(), lofrou(), orhuprou():

* **int usrnum**; the user number for the communications channel.
* **struct user *usrptr**; points to that channel’s "user" struct (see MAJORBBS.H). For example, usrptr->baud is his baud rate, usrptr->substt is his substate, etc.
* **struct extusr *extptr**; points to extendable in-memory data for the channel. (For upward compatibility, new in-
fields will be added here, and not to the user[] array.)
* **struct usracc *usaptr**; points to that channel’s "usracc" struct (see page 158). For example, usaptr->userid is his
User-ID, usaptr->usrpho is his phone number. This information is stored in a database.

## usrptr
Each user’s session on the BBS is a procession through a series of states. The states distinguish conditions like "waiting for him to type in his User-ID", "waiting for him to type in his password", or "waiting for him to decide whether to thread forward or backward from this Forum message".

The usrptr structure cuontains this state information, represented by three variables (see MAJORBBS.H). These represent the "context" of the user:
* **usrptr->class** Channel condition
* **usrptr->state** Module number in use
* **usrptr->substt** Sub-state number within the module selected, if any.

## Input related
The following global variables are available for any entry point where user input is expected. This includes sttrou() for lines of text when the user is "in" the module, and lonrou() and lofrou() when you’ve set up some supplemental interaction during log-on or log-off.

* int marge; the number of separate arguments (words) in the user’s input line
* char *margv[]; table of pointers to the "words" of the user’s input line
* char *margn{]; table of pointers to the ends of the input words
* int inplen; total length of the input line in bytes
* int pfnlvl; profanity level of the input (0 to 3, mild to severe)
