
You should put the test suite in the root folder of your project. The tests __should__ be placed inside the `tests` folder to keep things well organized, but this is not required.\
The test files **must** begin with the `test-` prefix (example: `test-MyFile.lua`). You can create as many subfolders as you wish, Lua-UT will recursively list all the .lua files and ignore the rest.\
To launch the suite, you just need to execute the `testsuite.lua` file placed in the Lua-UT root folder.\
\
Please note that **Linux is still not supported** at this stage.