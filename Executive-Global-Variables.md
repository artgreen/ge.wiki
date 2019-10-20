**Variables available to many of the entry points**
`The following global variables are set up by the executive before calling any of the entry points lonrou(), sttrou(), stsrou(), lofrou(), orhuprou():`
`usrptr->class`
`Channel condition:`
`VACANT = 0 ONLINE = 1`
`BBSPRV = 2.`
`SUPIPG = 3. SUPLON = 4`
`SUPLOF = 5 ACTUSR = 6`
`channel is not in use`
`call has been answered (getting User-ID and password)`
`acts similar to ACTUSR, except credit deduction and time limits don’t apply`
`(a service might take advantage of this) sign-up in progress (brand new user) supplemental log-on activity in progress`
`(using the lonrou() entry point) supplemental log-off activity in progress`
`(using the lofrou() entry point)`
`logged on (using the sttrou()) entry point`
`(Don't confuse usrptr->class with the user classes that Sysops define from the Remote Sysop ACCOUNT menu CLASS command -- the concepts are not related.)`
`int usrnum; the user number for the communications channel.`
`struct user *usrptr; points to that channel’s "user" struct (see MAJORBBS.H). For example, usrptr->baud is his baud rate, usrptr->substt is his substate, etc.`
`struct extusr *extptr; points to extendable in-memory data for the channel. (For upward compatibility, new in-memory`
`fields will be added here, and not to the user[] array.)`
`struct usracc *usaptr; points to that channel’s "usracc" struct (see page 158). For example, usaptr->userid is his`
`User-ID, usaptr->usrpho is his phone number. This information is stored in a database.`