There is a serie of available assertions, most of which are pretty much self-explanatory:

- `self.assertEquals(expected, value)` (**NOTE**: this should NOT be used to compare tables. There will be a different function/support for that later on)
- `self.assertNotEquals(expected, value)` (same as above)
- `self.assertIsString(value)`
- `self.assertIsNil(value)`
- `self.assertIsBoolean(value)`
- `self.assertIsNumber(value)`
- `self.assertIsFunction(value)`
- `self.assertIsTable(value)`
- `self.assertTrue(value)`
- `self.assertFalse(value)`
