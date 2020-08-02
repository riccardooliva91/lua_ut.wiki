## Writing your first test
There are a couple of things to keep in mind:
- Lua-UT tests should be **closure-based objects** instances. Your code, however, can be written in any way you want;
- the tests must extend the base `Test.lua` class;
- each test file must return an instance of the test itself;
- each test method must begin with the `test` prefix.

A quick example:
```lua
-- file: test\tests\test-MyFirstTest.lua
require('test.Test') -- require the base test class

function testMyFirstTest()
	local self = Test() -- extend the base test class

	function self.testMyTestMethod() -- the test method
		self.assertTrue(true)
	end

	return self
end

return testMyFirstTest()
```

## Test setup and teardown
Each test file can have a `setUp` and a `tearDown` method you can use to prepare your test environment. The said methods will be launched before and after **each** test of the class. If you create some (let's say) global variable mock in the `setUp`, it will be your care to unset ti in the `tearDown` method.\
\
For example:
```lua
-- file: test\tests\test-MyFirstTest.lua
require('test.Test') -- require the base test class

function testMyFirstTest()
	local self = Test() -- extend the base test class

	function self.setUp()
		MyGlobal = {} -- example global setup
	end

	function self.testMyTestMethod() -- the test method
		local test   = require('src.TestedClass.lua')
                local result = test.testedMethodWhichReturnsTrue()
                self.assertTrue(result)
	end

	function self.tearDown()
		MyGlobal = nil -- example global teardown
	end

	return self
end

return testMyFirstTest()
```