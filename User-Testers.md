
# Getting the latest build

You can find the latest stable build by clicking the green tick on the repository home page,
then clicking 'details'

> N.B If it shows a red cross, then the latest build has failed. You can look in the 'Actions' tab for the latest green tick.

> N.B If it shows an orange dot, then the latest build is still in progress. It should only take a couple of minutes.

![Screen Shot 2021-12-06 at 8 29 54 pm](https://user-images.githubusercontent.com/50697488/144918239-f842a66b-2ae4-4ffc-85bf-262748e1e29e.png)

![Screen Shot 2021-12-06 at 8 30 00 pm](https://user-images.githubusercontent.com/50697488/144918237-8f409889-cff1-405e-b2a4-64c2834ea13d.png)

After clicking the tick, you'll be taken to see the cloud build.
On the summary tab, you can see the jar artifact created by the build.

![Screen Shot 2021-12-06 at 8 30 38 pm](https://user-images.githubusercontent.com/50697488/144918233-2bfede16-4193-4d9d-9182-9cd78a625edc.png)

# Execution
You should be able to run by double clicking, but I suggest running the game via the console so that the output can be saved and included in crash reports.

Most terminals allow you to `ctrl+s` to save it to disk. ***Windows does not. See below.***

## Checking that java is installed
`java --version` will run and give you a version string. X6 requires Java 1.8 or higher.

## Running
***On windows***, to save the output of this command use :
`java -jar /path/to/desktop-1.0.jar > c:\PATH\TO\FOLDER\OUTPUT.txt | type c:\PATH\TO\FOLDER\OUTPUT.txt`

Otherwise just `java -jar /path/to/desktop-1.0.jar`

If you want to save the console output on linux, you'll just have to figure it out the same way you do for everything else about your computer...

# Getting help
A simple help text has *only just* been added. Whilst it's content is bare bones, this is where you can learn how to interact and play with the game, especially in future builds.


# Reporting
[Fill out this form](https://forms.gle/ZXovLtFSh4Ps4Gx36) for any issues, crashes, confusion or suggestions.
