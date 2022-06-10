The IDE as a whole opens HTML documents into a DocumentEditor, represented by the tab containing the rendered view of the document.

A DocumentEditor is a wrapper to contain a file which may be edited, and will render it.

The remaining GUI in the IDE, such as the docks, automatically update themselves when documents are edited or switched between, to represent and modify the currently selected DocumentEditor.

Document read and writes are achieved through the MVC, and notifications of document change / edits are archived through the EventNotification service.