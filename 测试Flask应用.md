_部分翻译自http://flask.pocoo.org/docs/0.12/testing/#testing_

_**> 没测试过的东西等于废品**_

本文利用python中自带的**unittest**包来进行测试部署在无服务器上的flaskr。

## 测试骨架

为了测试该应用，我们再添加一个模块（第一个模块是flaskr本身）以搭建测试骨架：

``` py
import os
import flaskr
import unittest
import tempfile

class FlaskrTestCase(unittest.TestCase):

    def setUp(self):
        self.db_fd, flaskr.app.config['DATABASE'] = tempfile.mkstemp()
        flaskr.app.testing = True
        self.app = flaskr.app.test_client()
        with flaskr.app.app_context():
            flaskr.init_db()

    def tearDown(self):
        os.close(self.db_fd)
        os.unlink(flaskr.app.config['DATABASE'])

if __name__ == '__main__':
    unittest.main()
```

 **setUp()** 方法中的代码创建了一个新的客户前端，同时初始化了一个新的数据库。该function在每次独立测试进行前都会被调用。为了在测试后能删除数据库，我们在 **tearDown()** 方法中关闭并且删除此文件。

在flaskr中，我们使用的是sqlite3数据库，这个数据库是基于文件的，因而我们可以很容易的利用tempfile模块创建一个临时数据库并对他进行初始化。 **mkstemp()** 的功能有两个：返回一个low-level文件操作句柄以及给文件随机命名，我们利用后者对数据库进行命名。我们用不到 _db_fd_ 因而用 **os.close()** 功能来将其关闭。 

此时执行命令：

` ~ $ python setup.py test`

则会的到以下数据：

```
running pytest
Searching for pytest
Best match: pytest 3.1.3
Processing pytest-3.1.3-py2.7.egg
Using /home/abcd/.eggs/pytest-3.1.3-py2.7.egg
Searching for py>=1.4.33
Best match: py 1.4.34
Processing py-1.4.34-py2.7.egg
Using /home/abcd/.eggs/py-1.4.34-py2.7.egg
running egg_info
writing requirements to flaskr.egg-info/requires.txt
writing flaskr.egg-info/PKG-INFO
writing top-level names to flaskr.egg-info/top_level.txt
writing dependency_links to flaskr.egg-info/dependency_links.txt
package init file 'flaskr/__init__.py' not found (or not a regular file)
reading manifest file 'flaskr.egg-info/SOURCES.txt'
reading manifest template 'MANIFEST.in'
writing manifest file 'flaskr.egg-info/SOURCES.txt'
running build_ext
=============================================================== test session starts ================================================================
platform linux2 -- Python 2.7.6, pytest-3.1.3, py-1.4.34, pluggy-0.4.0
rootdir: /home/abcd, inifile:
collected 0 items 
=========================================================== no tests ran in 1.98 seconds ===========================================================
18:09 ~ $ 
```

虽然我们没进行实际的测试，但最起码我们已经知道我们的flaskr在语法上是没问题了，否则在途中就会出现意外提示。

## 第一个测试

现在进行第一个测试。首先要测试的是如果我们进入主页会显示“No entries here so far”。我们给我们的类中加入一个新的测试方法，如下：

``` py
class FlaskrTestCase(unittest.TestCase):

    def setUp(self):
        self.db_fd, flaskr.app.config['DATABASE'] = tempfile.mkstemp()
        flaskr.app.testing = True
        self.app = flaskr.app.test_client()
        with flaskr.app.app_context():
            flaskr.init_db()

    def tearDown(self):
        os.close(self.db_fd)
        os.unlink(flaskr.app.config['DATABASE'])

    def test_empty_db(self):
        rv = self.app.get('/')
        assert b'No entries here so far' in rv.data
```

请注意该测试函数以 _test_ 开头； **unittest** 可自动识别并用以进行测试。

利用 _self.app.get_ 我们可向应用发送一个 *HTTP* 的给出的路径 `get` 请求。返回值为为一个 _response_class_ 对象。现在，我们可以使用 *data* 属性将他转换为字符串属性以便于查看。这个例子里，要确认 `'No entries here so far'` 是输出的一部分。

再次运行，你应该看到测试通过的结果如下：

```
$ python flaskr_tests.py
.
----------------------------------------------------------------------
Ran 1 test in 0.034s

OK


