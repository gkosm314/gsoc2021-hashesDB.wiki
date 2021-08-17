# Project Journal
Hello!

This is a personal journal in which I will describe my journey through the Google Summer of Code 2021 program.

I will regularly add logs that briefly describe the project's progression. In this way it will be easier to keep track of the project's progress.

## Schedule
During Weeks 1-5 I will have to split my time between studying for my semester exams and working on my project for the Google Summer of Code program. After discussion with my mentor, we agreed on a flexible work schedule that allows me to both make progress in a steady pace and maintain a reasonable exam performance. We plan on compensating for any lost progress by working more during Weeks 6-10 (approx. 30 hours/week).

## Note
Sometimes the commits are submitted some days later than the day mentioned in this journal. This journal describes when the changes took places locally.

## Table of Contents
1. [Week 1](https://github.com/gkosm314/gsoc2021-hashesDB/wiki/Project-Journal#week-1)
2. [Week 2](https://github.com/gkosm314/gsoc2021-hashesDB/wiki/Project-Journal#week-2)
3. [Week 3](https://github.com/gkosm314/gsoc2021-hashesDB/wiki/Project-Journal#week-3)
4. [Week 4](https://github.com/gkosm314/gsoc2021-hashesDB/wiki/Project-Journal#week-4)
5. [Week 5](https://github.com/gkosm314/gsoc2021-hashesDB/wiki/Project-Journal#week-5)
6. [Week 6](https://github.com/gkosm314/gsoc2021-hashesDB/wiki/Project-Journal#week-6)
7. [Week 7](https://github.com/gkosm314/gsoc2021-hashesDB/wiki/Project-Journal#week-7)
8. [Week 8](https://github.com/gkosm314/gsoc2021-hashesDB/wiki/Project-Journal#week-8)
9. [Week 9](https://github.com/gkosm314/gsoc2021-hashesDB/wiki/Project-Journal#week-9)
10. [Week 10](https://github.com/gkosm314/gsoc2021-hashesDB/wiki/Project-Journal#week-10)

## Week 1

### June 7, 2021

Reviewed proper dependencies management in Python.

__Articles/documentation pages__:
* [A non-magical introduction to Pip and Virtualenv for Python beginners](https://www.dabapps.com/blog/introduction-to-pip-and-virtualenv-python/)
* [venv — Creation of virtual environments](https://docs.python.org/3/library/venv.html)
* [The Package Dependency Blues](https://blog.miguelgrinberg.com/post/the-package-dependency-blues)
* [pip documentation - pip freeze](https://pip.pypa.io/en/latest/cli/pip_freeze/#pip-freeze)
* [setup.py vs requirements.txt](https://caremad.io/posts/2013/07/setup-vs-requirement/)
* [Installing packages using pip and virtual environments](https://packaging.python.org/guides/installing-using-pip-and-virtual-environments/)

__Important Commits__: 
* [Organised the repo's file system. Created local build enviroment. ](https://github.com/gkosm314/gsoc2021-hashesDB/commit/f0fb94937b55290f8fe853a44b80bbdd1a6b2fee)
* [Created requirements.txt ](https://github.com/gkosm314/gsoc2021-hashesDB/commit/c98f3789d8c90e99886cb1e2a95d1c13c761c28f)

### June 8, 2021

Began working on the _create_ command.

Worked on the creation of the .db file and on the _--overwrite_ flag.

__Related Issues__:
* [Implement "create" command](https://github.com/eellak/gsoc2021-hashesDB/issues/6)

__Important Commits__:
* [create.py - First Upload](https://github.com/gkosm314/gsoc2021-hashesDB/commit/b39498651c2f1ed486f02e9a90b6102f8003f3dd)
* [Updated commands_draft.txt so that it includes --overwrite_flag ](https://github.com/gkosm314/gsoc2021-hashesDB/commit/1ef2451c2cec6cff5803341d9849e4be050b0e08)

### June 9, 2021

Fixed a bug regarding file deletion on overwrite during the execution of the _create_ command with the _--overwrite_ flag.

Worked on database initialization.

__Related Issues__:
* [Implement "create" command](https://github.com/eellak/gsoc2021-hashesDB/issues/6)

__Important Commits__:
* [Fixed bug - changed os.remove() to remove()](https://github.com/gkosm314/gsoc2021-hashesDB/commit/e93d8febdcb0bed86381eaf365133ac98242e3e0)
* [create.py - Create tables](https://github.com/gkosm314/gsoc2021-hashesDB/commit/1bce13221af68c1c3955e9f0b94fdbee1733848a)

### June 10, 2021

Specified foreign keys at the creation of the database schema.

Wrote docstrings and comments for _create.py_

__Related Issues__:
* [Implement "create" command](https://github.com/eellak/gsoc2021-hashesDB/issues/6)
* [Add foreign keys to the implementation of "create" command](https://github.com/eellak/gsoc2021-hashesDB/issues/12)
* [Add comments to "create" implementation](https://github.com/eellak/gsoc2021-hashesDB/issues/8)

__Important Commits__:
* [create.py - Added foreign keys](https://github.com/gkosm314/gsoc2021-hashesDB/commit/87bf7cf317cf604b09308c102ba5a6ab773c18cc)
* [create.py - Added docstrings](https://github.com/gkosm314/gsoc2021-hashesDB/commit/1e972a0389a46d98a0817dff75e8bf71a7f361a0)

### June 11, 2021

Read articles related to error-handling:

__Articles/documentation pages__:
* [Robust exception handling - Eli Bendersky's website](https://eli.thegreenplace.net/2008/08/21/robust-exception-handling)
* [Re-raising Exceptions - Ian Bicking](https://www.ianbicking.org/blog/2007/09/re-raising-exceptions.html)
* [A Comprehensive Guide to Handling Exceptions in Python](https://betterprogramming.pub/a-comprehensive-guide-to-handling-exceptions-in-python-7175f0ce81f7)

## Week 2

### June 14, 2021

Studied SQLAlchemy Core documentation and tutorials

### June 15, 2021

Extended command set so that commands can run standalone.

Changed format of the _import_ and _export_ commands.

Made small changes to some function names for better readability.

Began setting up an `App` class.

Wrote `App().__init__()` and thought about the structure of said class

__Related Issues__:
* [Commands may be standalone](https://github.com/eellak/gsoc2021-hashesDB/issues/37)

__Important Commits__:
* [Extended commands so that they are stand-alone](https://github.com/gkosm314/gsoc2021-hashesDB/commit/1100feeaea961fc9ba3da0fe8d8e6d59304f2838)
* [Removed undo command, Added db_path_parameter to import/export commands](https://github.com/gkosm314/gsoc2021-hashesDB/commit/87b433012f90caf1b72ce59e557a9b1c37224c1a)
* [Created class 'app' and began building its constructor. ](https://github.com/gkosm314/gsoc2021-hashesDB/commit/fa1a48d3ed9bdff5389f11d7c840c4fb91739314)

### June 16, 2021

Created _initialize_database.py_ for functions related to the initialization of the database instantly after its creation.

Implemented _initialize_db_information_, a function that initializes DB_INFORMATION table.

Other minor improvements regarding readability in `App` class

Added `max_threads` initialization in `App().__init__`

Filled `App.create()` so that it calls the create function from _create.py_.

__Related Issues__:
* [Implement "create" command](https://github.com/eellak/gsoc2021-hashesDB/issues/6)
* [Initialize DB_INFORMATION table when the database is created](https://github.com/eellak/gsoc2021-hashesDB/issues/17)

__Important Commits__:
* [Changed app.py](https://github.com/gkosm314/gsoc2021-hashesDB/commit/2de4f4bfa18d92e9b8df0a70ce5eaaebca697c65)
* [Initialization of DB_INFORMATION](https://github.com/gkosm314/gsoc2021-hashesDB/commit/f74c334f5343eeb333d34476d144b45f08f27686)
* [Changed imports and added db initialization - create.py ](https://github.com/gkosm314/gsoc2021-hashesDB/commit/6c2ae6cecd6bed0d23a44df2c5cda012852af3dd)

### June 17, 2021

Implemented _threads_ command.

__Related Issues__:
* [Implement "threads" command](https://github.com/eellak/gsoc2021-hashesDB/issues/11)

__Important Commits__:
* [Implemented threads command](https://github.com/gkosm314/gsoc2021-hashesDB/commit/eb5582079e05b960f96e4d01dfc4d9bcdc4da39a)
* [Wrote docstring for App().threads() method](https://github.com/gkosm314/gsoc2021-hashesDB/commit/05434e25284223875060f028a33167e5e5e41ecd)

### June 18, 2021

Implemented _status_ command.

__Related Issues__:
* [Implement "status" command](https://github.com/eellak/gsoc2021-hashesDB/issues/22)

__Important Commits__:
* [Implemented status command](https://github.com/eellak/gsoc2021-hashesDB/commit/a379363c04fd6dd4723149f23cba17275b393a56)

## Week 3

### June 21, 2021

Implemented _about_ command 

__Related Issues__:
* [Implement "about" command](https://github.com/eellak/gsoc2021-hashesDB/issues/9)

__Important Commits__:
* [Implemented about command](https://github.com/eellak/gsoc2021-hashesDB/commit/a379363c04fd6dd4723149f23cba17275b393a56)

### June 22, 2021

Enhanced _initialize_database.py_ so that the HASH_FUNCTION table is populated with the appropriate data immediately after the creation of the database. More scan codes will be added once the _scan_ command is finished.

__Related Issues__:
* [Initialize SCAN_CODE table when the database is created](https://github.com/eellak/gsoc2021-hashesDB/issues/19)

__Important Commits__:
* [Initialize SCAN_CODE table when the database is created.](https://github.com/gkosm314/gsoc2021-hashesDB/commit/825b45e81dc3ac6abba5f74f427fd53262ed8ff4)

### June 23, 2021

Studied SQLAlchemy ORM documentation and tutorials

### June 24, 2021

Enhanced _initialize_database.py_ so that the HASH_FUNCTION table is populated with the appropriate data immediately after the creation of the database.

__Related Issues__:
* [Initialize HASH_FUNCTION table when the database is created](https://github.com/eellak/gsoc2021-hashesDB/issues/20)

__Important Commits__:
* [Initialize HASH_FUNCTION table when the database is created](https://github.com/gkosm314/gsoc2021-hashesDB/commit/d04ebd0b41c5cb08ecf4d9f0995c70e2bda2b7a5)

### June 25, 2021
Wrote several comments in the discussions related to a number of issues that were ready to close, describing how they were resolved.

Made changes to the `App.status()` method in order to close the related issue.

__Related Issues__:
* [Implement "status" command](https://github.com/eellak/gsoc2021-hashesDB/issues/22)

__Important Commits__:
* [app.py - Imported os.getcwd](https://github.com/gkosm314/gsoc2021-hashesDB/commit/c92eb825b5ee81c71297f8f41e6f64b86084fad6)

## Week 4

### June 28, 2021

Started working on the _dbinfo_, _use_, _unuse_, _save_ and _rollback_ commands.

Fixed [issue #44](https://github.com/eellak/gsoc2021-hashesDB/issues/44)

__Related Issues__:
* [Implement "dbinfo" command](https://github.com/eellak/gsoc2021-hashesDB/issues/14)
* [Implement "use" command](https://github.com/eellak/gsoc2021-hashesDB/issues/23)
* [Implement "unuse" command](https://github.com/eellak/gsoc2021-hashesDB/issues/24)
* [Implement "save" command](https://github.com/eellak/gsoc2021-hashesDB/issues/25)
* [Implement "rollback" command](https://github.com/eellak/gsoc2021-hashesDB/issues/26)
* [Do not create an uninitialized .db file if the creation of a new database fails](https://github.com/eellak/gsoc2021-hashesDB/issues/44)

__Important Commits__:
* [Fixed issue eellak#44](https://github.com/gkosm314/gsoc2021-hashesDB/commit/706399de3906a1093ea3e80b97e3276b7085e13d)

### June 29, 2021

Conitnued working on the _dbinfo_, _use_, _unuse_, _save_ and _rollback_ commands.

Declared mapping between classes and tables. These classes will be used by the SQLAlchemy ORM.

__Related Issues__:
* [Implement "dbinfo" command](https://github.com/eellak/gsoc2021-hashesDB/issues/14)
* [Implement "use" command](https://github.com/eellak/gsoc2021-hashesDB/issues/23)
* [Implement "unuse" command](https://github.com/eellak/gsoc2021-hashesDB/issues/24)
* [Implement "save" command](https://github.com/eellak/gsoc2021-hashesDB/issues/25)
* [Implement "rollback" command](https://github.com/eellak/gsoc2021-hashesDB/issues/26)

__Important Commits__:
* [table_classes.py - Created classes representing instances of each table](https://github.com/gkosm314/gsoc2021-hashesDB/commit/9fe5a5da87dc1ce68f4a3833af4e0357f9cd0a3e)

### June 30, 2021

Installed [xxhash](https://pypi.org/project/xxhash/) python library

__Important Commits__:
* [Added xxhash python library to requirements.txt](https://github.com/gkosm314/gsoc2021-hashesDB/commit/bbc836062544672abfe789223d2c1276b04f8892)

### July 1, 2021

Wrote comments for some pieces of code that had been left without comments.

Rewrote and significantly expanded docstrings so that all docstrings follow the same pattern.

Began working on some changes so that the whole project follows SQLAlchemy ORM, since some parts were initially written in SQLAlchemy Core.

Conitnued working on the _dbinfo_, _use_, _unuse_, _save_ and _rollback_ commands.

### July 3, 2021

Commited the changes I've been working at during this week. This changes include:

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;-Implementation of the dbinfo, use, unuse, exit, save, rollback and clear commands.

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;-Making necessary changes so that the project uses SQLAlchemyORM instead of SQLAlchemy Core from now on.

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;-Building two classes (Db and NoDb) that provide an interface to modify the currently used database.

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;-Changing the code so that the aforementioned interface is utilized.

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;-More detailed docstrings for every function/method written so far.

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;-Added new comments to improve code readability.

__Related Issues__:
* [Implement "dbinfo" command](https://github.com/eellak/gsoc2021-hashesDB/issues/14)
* [Implement "use" command](https://github.com/eellak/gsoc2021-hashesDB/issues/23)
* [Implement "unuse" command](https://github.com/eellak/gsoc2021-hashesDB/issues/24)
* [Implement "save" command](https://github.com/eellak/gsoc2021-hashesDB/issues/25)
* [Implement "rollback" command](https://github.com/eellak/gsoc2021-hashesDB/issues/26)
* [Implement "clear" command](https://github.com/eellak/gsoc2021-hashesDB/issues/27)

__Important Commits__:
* [Update app.py](https://github.com/gkosm314/gsoc2021-hashesDB/commit/c680cdc9b42ab8d105042bfb70c8303487624737)
* [Add files via upload](https://github.com/gkosm314/gsoc2021-hashesDB/commit/faeaa3416c03d6c76a55fed10b39fa26cb50c2ae)
* [initialize_database.py - Use SQLAlchemyORM](https://github.com/gkosm314/gsoc2021-hashesDB/commit/f3f36e74162a8b1334f31ba4515312ba2a3f2ff7)
* [Uploaded db.py](https://github.com/gkosm314/gsoc2021-hashesDB/commit/3215a466c63980833aa35639a1a25ab22695c79e)
* [Implement dbinfo command](https://github.com/gkosm314/gsoc2021-hashesDB/commit/bec95890631678c8334eab003e1d2b5538c0cabd)
* [Implement use command](https://github.com/gkosm314/gsoc2021-hashesDB/commit/72f2bd8f7c726f85387df646b019572fe83c0442)
* [Implement unuse command](https://github.com/gkosm314/gsoc2021-hashesDB/commit/b36740dfeebfcdd9aedf387e50dc296ba010d259)
* [Implement save command](https://github.com/gkosm314/gsoc2021-hashesDB/commit/ad5d5c60c40b27f198e295662537f07033693647)
* [Implement rollback command](https://github.com/gkosm314/gsoc2021-hashesDB/commit/add78ca0c6b07d53c6c9d4833c59aa084bade351)
* [Implement clear command](https://github.com/gkosm314/gsoc2021-hashesDB/commit/d973ee93ac1f049b6a0b2bdbd49727953976cdba)


## Week 5

_**Note: This week was the final week of my semester exams. Therefore, I faced some time management difficulties. For this reason, I did not reach my goals for this week.**_

### July 6, 2021

Started reading articles online related to the implementation of the 'scan' command.

__Related Issues__:
* [Implement "scan" command](https://github.com/eellak/gsoc2021-hashesDB/issues/58)

### July 7, 2021

Started working at the 'scan' command.

__Related Issues__:
* [Implement "scan" command](https://github.com/eellak/gsoc2021-hashesDB/issues/58)

### July 9, 2021

Uploaded the code I have written so far regarding the scan command.

__Related Issues__:
* [Implement "scan" command](https://github.com/eellak/gsoc2021-hashesDB/issues/58)

__Important Commits__:
* [app.py - Introduced scan method for the App() class](https://github.com/gkosm314/gsoc2021-hashesDB/commit/68ab7dfec7eaaef176262d713c8b716e4676f15c)
* [db.py - Introduced scan method for the Db() and NoDb() classes](https://github.com/gkosm314/gsoc2021-hashesDB/commit/e18ea59206d7c1b9c711f0f7039903565d1da1fa)

## Week 6

### July 13, 2021

Wrote documentation for the database schema

__Related Issues__:
* [Create database schema](https://github.com/eellak/gsoc2021-hashesDB/issues/1)
* [Write documentation for the database schema](https://github.com/eellak/gsoc2021-hashesDB/issues/2)

__Important Commits__:
* [Uploaded .txt file which documents the schema of the hashesDB database](https://github.com/eellak/gsoc2021-hashesDB/pull/66/commits/c2c891619ab6bd5bf1bb976e2c3c2ccbaf2a567c)

### July 14, 2021

Implemented schema() method for the App class

__Related Issues__:
* [Implement "schema" command](https://github.com/eellak/gsoc2021-hashesDB/issues/16)

__Important Commits__:
* [Implemented schema() method for the App class](https://github.com/eellak/gsoc2021-hashesDB/pull/66/commits/c933efaee924f1da8d345f3147d8d34b0e5438fa)

### July 15, 2021

Defined relationships mapping using SQLAlchemy ORM's `.relationship()` method

__Related Issues__:
* [Define related objects in the table_classes.py file](https://github.com/eellak/gsoc2021-hashesDB/issues/21)

__Important Commits__:
* [Defined relationships mapping/Made minor changes to the schema](https://github.com/eellak/gsoc2021-hashesDB/pull/66/commits/7cf96217f3e4cc2cd82eb22016ab3e8839991b8a)

### July 16, 2021

Completed function that checks if a database is a hashesDB database.

__Related Issues__:
* [Check that the database the user wants to use is a hashesDB database](https://github.com/eellak/gsoc2021-hashesDB/issues/21)

__Important Commits__:
* [Fixes issue eellak#21](https://github.com/gkosm314/gsoc2021-hashesDB/commit/fb90ea7f78cb8f2393a562a728d5e1cd6d616fe3)

## Week 7

### July 19, 2021

__Articles/documentation pages__:
* [argparse — Parser for command-line options, arguments and sub-commands](https://docs.python.org/3/library/argparse.html)
* [Argparse Tutorial](https://docs.python.org/3/howto/argparse.html)
* [How to Build Command Line Interfaces in Python With argparse](https://realpython.com/command-line-interfaces-python-argparse/)
* [Learn Enough Python to be Useful: argparse](https://towardsdatascience.com/learn-enough-python-to-be-useful-argparse-e482e1764e05)

### July 20, 2021

Began working on the argument parser.

__Related Issues__:
* [Describe the commands](https://github.com/eellak/gsoc2021-hashesDB/issues/3)
* [Write documentation for the commands](https://github.com/eellak/gsoc2021-hashesDB/issues/4)
* [Commands may be standalone](https://github.com/eellak/gsoc2021-hashesDB/issues/37)
* [command line options](https://github.com/eellak/gsoc2021-hashesDB/issues/65)
* [Implement "help" command](https://github.com/eellak/gsoc2021-hashesDB/issues/13)
* [Implement the argument parser](https://github.com/eellak/gsoc2021-hashesDB/issues/69)

__Important Commits__:
* [Completed commands description](https://github.com/eellak/gsoc2021-hashesDB/pull/78/commits/e898bfc47182dcf0877b3f6d8ecaa03f4c476f3f)

### July 21, 2021

Wrote the argument parser

__Related Issues__:
* [Implement "version" command](https://github.com/eellak/gsoc2021-hashesDB/issues/10)
* [Implement "help" command](https://github.com/eellak/gsoc2021-hashesDB/issues/13)
* [Implement the argument parser](https://github.com/eellak/gsoc2021-hashesDB/issues/69)

__Important Commits__:
* [parser.py Initial upload](https://github.com/eellak/gsoc2021-hashesDB/pull/79/commits/88548a7a0564dfa2ced3507f51efae19a5f8a991)
* [subcommands.py - Initial upload](https://github.com/eellak/gsoc2021-hashesDB/pull/79/commits/0593be76518f75aa6263376ec2c867f5afae71f0)

### July 22, 2021

Implemented 'hash-functions' and 'hash-is-available' commands

__Related Issues__:
* [Implement "hash-functions" command](https://github.com/eellak/gsoc2021-hashesDB/issues/70)
* [Implement "hash-is-available" command](https://github.com/eellak/gsoc2021-hashesDB/issues/71)

__Important Commits__:
* [app.py - Added .hash_functions method to the App() class](https://github.com/eellak/gsoc2021-hashesDB/pull/75/commits/9f91595a2dd2f0e6f19086b66d6657400c1ffc11)
* [db.py - Implemented hash-functions command](https://github.com/eellak/gsoc2021-hashesDB/pull/75/commits/1e335518f218a0d90751b8478ac6cf11c149e9df)
* [app.py - Added .hash_is_available method to the App() class](https://github.com/eellak/gsoc2021-hashesDB/pull/76/commits/f138c1c5d1e724fbdc2f72a901c34815ae109704)
* [db.py - Implemented hash-is-available command](https://github.com/eellak/gsoc2021-hashesDB/pull/76/commits/f138c1c5d1e724fbdc2f72a901c34815ae109704)

### July 23, 2021

__Related Issues__:
* [Defining an App object with a parameter](https://github.com/eellak/gsoc2021-hashesDB/issues/72)

__Important Commits__:
* [Fixes issue #72](https://github.com/eellak/gsoc2021-hashesDB/pull/73/commits/be1d9db454bdd2dcc369688f3dbdf7b9a98a70e5)

## Week 8

### July 26, 2021

__Articles/documentation pages__:
* [csv — CSV File Reading and Writing](https://docs.python.org/3/library/csv.html)
* [Reading and Writing CSV Files in Python](https://realpython.com/python-csv/)
* [json — JSON encoder and decoder](https://docs.python.org/3/library/json.html)
* [Working With JSON Data in Python](https://realpython.com/python-json/)
* [YAML Tutorial Quick Start: A Simple File](https://www.cloudbees.com/blog/yaml-tutorial-everything-you-need-get-started)
* [Reading and Writing YAML to a File in Python](https://stackabuse.com/reading-and-writing-yaml-to-a-file-in-python)
* [PyYAML Documentation](https://pyyaml.org/wiki/PyYAMLDocumentation)

__Related Issues__:
* [Work on [-o output_parameter] parameter](https://github.com/eellak/gsoc2021-hashesDB/issues/29)
* [Implement output in TXT format](https://github.com/eellak/gsoc2021-hashesDB/issues/30)
* [Implement output in CSV format](https://github.com/eellak/gsoc2021-hashesDB/issues/31)
* [Implement output in JSON format](https://github.com/eellak/gsoc2021-hashesDB/issues/32)
* [Implement output in YAML format](https://github.com/eellak/gsoc2021-hashesDB/issues/33)
* [Implement output in XML format](https://github.com/eellak/gsoc2021-hashesDB/issues/34)

### July 27, 2021

Worked on the `sql` command
Worked on the `export` command

__Related Issues__:
* [Implement "sql" command](https://github.com/eellak/gsoc2021-hashesDB/issues/74)
* [Implement "export" command](https://github.com/eellak/gsoc2021-hashesDB/issues/36)

__Important Commits__:
* [app.py - Added .sql_query() method](https://github.com/eellak/gsoc2021-hashesDB/pull/89/commits/5b59fb07c5365083650c8867b1547408519f6990)
* [db.py - Implemented SQL query command](https://github.com/eellak/gsoc2021-hashesDB/pull/89/commits/2d90e30d6d360160dc429b725b893a8fe08f11a9)
* [db.py - Implemented export commands](https://github.com/eellak/gsoc2021-hashesDB/pull/91/commits/74651ae1c22dd0ac0a4f2985fb47a744aaf93e5e)
* [app.py - Added .export_db() method](https://github.com/eellak/gsoc2021-hashesDB/pull/91/commits/f3ba8f6b9acf72189cfac6dd965753255ff69c92)

### July 28, 2021

Worked on the REPL (interactive dialog)
Fixed a bug in the `clear` command

__Related Issues__:
* [Implement REPL (interactive toplevel)](https://github.com/eellak/gsoc2021-hashesDB/issues/77)
* ['clear' command should work independently of the database schema](https://github.com/eellak/gsoc2021-hashesDB/issues/88)

__Important Commits__:
* [parser.py - Added REPL support](https://github.com/eellak/gsoc2021-hashesDB/pull/92/commits/f37b11746879539126ce6c9dee166e67a0fec9b9)
* [Renamed clear command to reset](https://github.com/eellak/gsoc2021-hashesDB/pull/90/commits/762efc76d49e83de9543344df32339c72c91f331)
* [db.py - Changed implementation of reset](https://github.com/eellak/gsoc2021-hashesDB/pull/90/commits/7973f8a85ac8e83adc2f6c14057c2ce6692d2005)
* [initialize_database.py - Added initialize_db_from_session_function](https://github.com/eellak/gsoc2021-hashesDB/pull/90/commits/113326c69d1a24a182846b6e232bbdbac05f44f6)

### July 29, 2021

Fixed issue #80

__Related Issues__:
* [Subcommands other than 'create' and 'use' should throw an error when applied to databases that do not exist ](https://github.com/eellak/gsoc2021-hashesDB/issues/80)

__Important Commits__:
* [Fixes issue #80](https://github.com/eellak/gsoc2021-hashesDB/pull/93/commits/41e0c9332e234be6ad8a39cfe441b6a81ecb5894)

### July 30, 2021

Worked on the `search` command

__Related Issues__:
* [Implement "search" command](https://github.com/eellak/gsoc2021-hashesDB/issues/39)

### July 31, 2021

Worked on the `scan` command (Github scanning)

__Related Issues__:
* [Implement 'scan' command](https://github.com/eellak/gsoc2021-hashesDB/issues/58)
* [Scan Github links](https://github.com/eellak/gsoc2021-hashesDB/issues/60)

### August 1, 2021

Worked on the `scan` command (Gitlab scanning)
Reused code written the previous day(31/7) by creating proper abstractions that allow more related features (e.g. support for Bitbucket) to be easily added in the future.

__Related Issues__:
* [Implement 'scan' command](https://github.com/eellak/gsoc2021-hashesDB/issues/58)
* [Scan Gitlab links](https://github.com/eellak/gsoc2021-hashesDB/issues/61)

## Week 9

### August 2, 2021

Worked on the `scan` command (Local targets scanning)

__Related Issues__:
* [Implement 'scan' command](https://github.com/eellak/gsoc2021-hashesDB/issues/58)
* [Scan files locally](https://github.com/eellak/gsoc2021-hashesDB/issues/63)

### August 3, 2021

Worked on the `scan` command (Software Heritage ID support)

__Related Issues__:
* [Implement 'scan' command](https://github.com/eellak/gsoc2021-hashesDB/issues/58)

### August 5, 2021

Worked on the `scan` command (scan codes)

__Related Issues__:
* [Implement 'scan' command](https://github.com/eellak/gsoc2021-hashesDB/issues/58)

All the commits related to the scan command can be found in the following Pull Request:

[ [PR] 'scan' command #100 ](https://github.com/eellak/gsoc2021-hashesDB/pull/100)

## Week 10

### August 9, 2021

Fixed bugs on scan command.

__Related Issues__:
* [HashObject.get_hash() won't work for shake_128 and shake_256 hashes](https://github.com/eellak/gsoc2021-hashesDB/issues/106)
* [Close file in insert_hash() function after hash calculation](https://github.com/eellak/gsoc2021-hashesDB/issues/107)

__Related Pull Requests__:
* [Fix bugs of scan command](https://github.com/eellak/gsoc2021-hashesDB/pull/109)

### August 10, 2021

Worked on the compare command

__Related Issues__:
* [Implement 'compare' command](https://github.com/eellak/gsoc2021-hashesDB/issues/95)

__Related Pull Requests__:
* [compare command](https://github.com/eellak/gsoc2021-hashesDB/pull/104)

### August 11, 2021

Worked on the stats command

__Related Issues__:
* [Implement 'stats' command](https://github.com/eellak/gsoc2021-hashesDB/issues/15)

__Related Pull Requests__:
* [stats command](https://github.com/eellak/gsoc2021-hashesDB/pull/105)

### August 12, 2021

Worked on the search-duplicates command

__Related Issues__:
* [Implement 'search-duplicates' command](https://github.com/eellak/gsoc2021-hashesDB/issues/94)

__Related Pull Requests__:
* [search-duplicates command](https://github.com/eellak/gsoc2021-hashesDB/pull/110)

### August 13, 2021

Worked on the import command

__Related Issues__:
* [Implement "import" command](https://github.com/eellak/gsoc2021-hashesDB/issues/35)

__Related Pull Requests__:
* [import command](https://github.com/eellak/gsoc2021-hashesDB/pull/111)


### August 14, 2021

Worked on a [presentation](https://github.com/eellak/gsoc2021-hashesDB/wiki/hashesdb-presentation) that presents my work for the final evaluation.


### August 15, 2021

Worked on [user documenation](https://github.com/eellak/gsoc2021-hashesDB/wiki/hashesdb-Documentation).

### August 16, 2021

Wrote unit tests

### August 17, 2021

Wrote unit tests

### August 18, 2021

Wrote unit tests