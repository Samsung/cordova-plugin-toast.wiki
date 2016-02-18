## Report a bug
If you find a bug, Please report it by making an issue on GitHub issues of each projects. It will be discussed and fixed by our contributors. If you want, you can fix the bug by making a Pull Request with your patch.

Your question or bug may have already been answered or fixed, be sure to search the issues first before putting in a duplicate issue.

Please provide as much information as possible so that anyone could reproduce the bug with your report.
It would be very helpful if the report includes these information:
* Device information what you've tested. Vendor, Model code, Firmware version and so on.
* Versions of TOAST and collaborated libraries.
* Step-by-step instructions on how to reproduce the issue, including any required system configuration changes.

## Pull Request
Before you make a PR:
* Explain your idea by making an issue on GitHub issues of each projects, especially when introducing new features.
* Run the `precommit` task by running below command on the project's root:

	```sh
	$ grunt precommit
	```
	It will check several rules that every code should follow like coding style and availability of building.

When you make a PR:
* Reference the issue you made for explaining your idea.

## Commit Message
When you leave commit message:
The most important thing is simple but needs to contain primary summary what you did.
And It is also recommended to start with capitalized verb the subject line.
For example:
  - Remove deprecated methods
Instead of:
  - methods are removed

## Coding Style
Basically, every code submission should pass the [JSHint](http://jshint.com/) and [JSCS](http://jscs.info/) rules that is defined at `.jshintrc` and `.jscsrc` which is located at root of each projects. You can test it by using running below command on your project's root.

```sh
$ grunt precommit
```

Several major rules are listed below:
* Requires 4 spaces for indentation.
* No trailing whitespace, blank lines should have no whitespace.
* Disallows newline before opening curly brace of all block statements.

	Code like this:
	```js
	function foo() {
	}
	```

	Instead of:
	```js
	function foo()
	{
	}
	```
* Requires all quote marks to be single quote: `'`