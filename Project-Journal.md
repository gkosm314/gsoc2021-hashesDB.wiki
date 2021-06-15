# Project Journal
Hello!

This is a personal journal in which I will describe my journey through the Google Summer of Code 2021 program. 

I will regularly add logs that briefly describe the project's progression.

## June 7, 2021

Reviewed proper dependencies management in Python.

Articles/documentation pages:
* [A non-magical introduction to Pip and Virtualenv for Python beginners](https://www.dabapps.com/blog/introduction-to-pip-and-virtualenv-python/)
* [venv — Creation of virtual environments](https://docs.python.org/3/library/venv.html)
* [The Package Dependency Blues](https://blog.miguelgrinberg.com/post/the-package-dependency-blues)
* [pip documentation - pip freeze](https://pip.pypa.io/en/latest/cli/pip_freeze/#pip-freeze)
* [setup.py vs requirements.txt](https://caremad.io/posts/2013/07/setup-vs-requirement/)
* [Installing packages using pip and virtual environments](https://packaging.python.org/guides/installing-using-pip-and-virtual-environments/)

Commits: 
* [Organised the repo's file system. Created local build enviroment. ](https://github.com/gkosm314/gsoc2021-hashesDB/commit/f0fb94937b55290f8fe853a44b80bbdd1a6b2fee)
* [Created requirements.txt ](https://github.com/gkosm314/gsoc2021-hashesDB/commit/c98f3789d8c90e99886cb1e2a95d1c13c761c28f)

## June 8, 2021

Began working on the _create_ command.

Worked on the creation of the .db file and on the _--overwrite_ flag.

Related Issues:
* [Implement "create" command](https://github.com/eellak/gsoc2021-hashesDB/issues/6)

Commits:
* [create.py - First Upload](https://github.com/gkosm314/gsoc2021-hashesDB/commit/b39498651c2f1ed486f02e9a90b6102f8003f3dd)
* [Updated commands_draft.txt so that it includes --overwrite_flag ](https://github.com/gkosm314/gsoc2021-hashesDB/commit/1ef2451c2cec6cff5803341d9849e4be050b0e08)

## June 9, 2021

Fixed a bug regarding file deletion on overwrite during the execution of the _create_ command with the _--overwrite_ flag.

Worked on database initialization.

Related Issues:
* [Implement "create" command](https://github.com/eellak/gsoc2021-hashesDB/issues/6)

Commits:
* [Fixed bug - changed os.remove() to remove()](https://github.com/gkosm314/gsoc2021-hashesDB/commit/e93d8febdcb0bed86381eaf365133ac98242e3e0)
* [create.py - Create tables](https://github.com/gkosm314/gsoc2021-hashesDB/commit/1bce13221af68c1c3955e9f0b94fdbee1733848a)

## June 10, 2021

Specified foreign keys at the creation of the database schema.

Wrote docstrings and comments for _create.py_

Related Issues:
* [Implement "create" command](https://github.com/eellak/gsoc2021-hashesDB/issues/6)
* [Add foreign keys to the implementation of "create" command](https://github.com/eellak/gsoc2021-hashesDB/issues/12)
* [Add comments to "create" implementation](https://github.com/eellak/gsoc2021-hashesDB/issues/8)

Commits:
* [create.py - Added foreign keys](https://github.com/gkosm314/gsoc2021-hashesDB/commit/87bf7cf317cf604b09308c102ba5a6ab773c18cc)
* [create.py - Added docstrings](https://github.com/gkosm314/gsoc2021-hashesDB/commit/1e972a0389a46d98a0817dff75e8bf71a7f361a0)

## June 11, 2021

Read articles related to error-handling:

Articles/documentation pages:
* [Robust exception handling - Eli Bendersky's website](https://eli.thegreenplace.net/2008/08/21/robust-exception-handling)
* [Re-raising Exceptions - Ian Bicking](https://www.ianbicking.org/blog/2007/09/re-raising-exceptions.html)
* [A Comprehensive Guide to Handling Exceptions in Python](https://betterprogramming.pub/a-comprehensive-guide-to-handling-exceptions-in-python-7175f0ce81f7)