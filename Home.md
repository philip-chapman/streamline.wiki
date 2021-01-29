What Is Streamline? (Please click [here](https://github.com/philip-chapman/streamline/wiki/Presentations-and-Screenshots) for some presentations and screenshots)

Microsoft® Windows™ desktop suite of applications, developed using Microsoft® WPF technology, based on .Net Framework™ 4.8, written in C# 7.3. The application depends on Microsoft® SQL Server™ RDBMS, current version 2019. Each product has been designed to run on a standard Windows™ desktop, and a server is not necessarily required.

Developing the list of activities is a forever ending task, some of which mimic methods found in the .Net Framework, and others that are of a high-level. As time progresses activities can be tailored to each potential client, reducing the complexity of the workflow diagram by developing activities containing multiple tailored methods.

Activities can have any number of properties assigned to them, depending on their purpose. Properties can be either required or optional, so the user does necessarily have to assigned values to all properties. Click [here ](http://www.philipchapman.me.uk/wp-content/uploads/2021/27/Streamline%20Activities.html)to view a list of activities currently available in Streamline.

The user can create ‘symbols’ that can be assigned to the properties attached to activities. These symbols contain values that are either passed into activities or used to retrieve values that activities have manipulated.

Symbols are strongly typed, which means, for example, that a property can defined as containing a numeric value and therefore only allowing a numeric symbol assigned to it. Many of the data types are similar to ones found in the .Net Framework, but there are other data types that are specific to Streamline, like FileContents which allows for the contents of a files to be stored in the same structure whether it’s a text file or a non-text file.

Decision operations are likewise strongly typed, allowing for a number of comparison operations depending on the data types involved. For example, numeric symbols can be compared using the Equals To, Greater Than, Less Than etc operations.

Apart from User-Defined symbols there are two other types of symbols that come shipped with Streamline. These symbols are ones that the user cannot change but give him/her the means to use frequently used values. These two symbol types are:

Constants – these are symbol that never change their values at any time, whether by the system or by the user. For example:

True
False
Zero
Pre-defined – these are symbols that are always defined by the system but are likely to change depending on the user’s environment. For example:

Current Date/Time
Application Temporary Folder
All shapes, whether they be activities or decisions, can be Annotated. This allows for the user to add comments describing the purpose of the workflow and the reasoning behind any work displayed in the diagram.

There is functionality that allows the activity developer to set Logging Messages against all activities. This means that the ResultsViewer (described later) can give more data on the internal workings of an activity, especially useful should something go wrong when a workflow runs.

Workflows can be converted into single activities by the user. This means that complex workflows can be compressed into a single customizable activity that can be used by all other workflows, rather like a library class in development terms. (This is currently work in progress).

When the user has completed the workflow to an acceptable standard, the workflow can be Validated. The validation process ensures that:

Each activity has a means of being entered by the workflow’s execution flow and a means of being exited.
All decisions have a ‘Yes’ and a ‘No’ exit path.
All activities that have ‘required’ properties have had symbols attached to them.
Decision shapes have been assigned correctly.
There are no orphaned shapes in the diagram.
A ‘Start Trigger’ has been assigned to the workflow. Start Triggers are described in a later section.
Having successfully validated a workflow the user can Debug the workflow within the application. This allows the user to see the flow of execution control step-by-step (in his/her own time). After each step the user can review the values of all symbols to ensure that each activity and decision is working as planned. If the workflow is not running as expected the debugger can be terminated and more work done on the workflow’s design, repeating this development process until he/she is satisfied that everything works as expected.

When satisfied that the workflow is working as planned the user should then Publish the workflow. This is a very simple process than assigns a version number to the current workflow and saves its state to the SQL database. This version of the workflow is frozen so that all future work performed on this workflow is done in the next version. The new version of the workflow is made publicly available so that it can be executed by another application in the Streamline suite called FlowControl.

All workflows must have a Start Trigger assigned to them. A Start Trigger allows the user to define how a workflow should be initiated. There are currently three methods available for workflow initiation:

Manual. The user selects the published workflow in FlowControl and runs the workflow on demand.
On a Schedule. This very similar to Windows Task Manager and allows the user to select a recurring date/time for the workflow to run.
On an Event. Currently there is one event-type, and that is a File System Watcher. The user selects a folder to watch for file changes (new, changed and deleted files) and when an event occurs the workflow will be run.
Published workflows are executed via a second member of the Streamline suite called FlowControl. This is a simple-looking application that sits in the background waiting for a Start Trigger to occur in order to run a workflow. It is also used to allow the user to execute a workflow manually.

When a workflow has run the results of that workflow run can be seen via the third member of the Streamline suite, ResultsViewer. The ResultsViewer displays a list of executed workflows allowing the user select one and view the execution of that workflow. This list can be filtered and sorted very easily to allow for easy selection of a workflow. If a workflow was cancelled by the user or if a workflow failed during execution the user will see this displayed in the ResultsViewer.

When the user selects a workflow run from the ResultsViewer he/she will:

See the workflow diagram that was saved when the workflow was published.
Move from shape to shape (activity/decision) to see the work performed by that shape. This will include the value of all symbols, whether the workflow was cancelled on a shape, or whether workflow errored on a shape.
Some activities contain complex data, such as the contents of a files. There is a viewer for ‘Extended Properties’ that shows the values of these complex data types. So, for example, if an activity read in a CSV file the user can view the contents of that CSV files, formatted correctly with column headers. There is also a ‘Hex Viewer’ if an activity has read in a non-text file, and a text viewer for standard text files.
Streamline has a built-in password manager called Padlock that provides the capability of storing passwords for both [Test] and [Live] environments. [Test] passwords can only be used in the Streamline debugger, and [Live] passwords can only be used within FlowControl. Passwords are encrypted using the AES Rijndael block cypher algorithm within a secured SQL Server database.

When debugging a workflow, the user can set ‘Conditional Breakpoints’. Conditional Breakpoints are conditions set against user-defined symbols which, when met, forces the debugger to pause so that the user can take a closer look at what is happening inside the workflow.

Workflows can be exported to text files and then imported onto another machine. This means that workflows can be developed ‘off-site’ and then e-mailed to a client and imported into their own Streamline installation.