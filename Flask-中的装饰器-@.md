  在Flask的教程里给出的示例flaskr.py里有这么几行：
```py
app = Flask(__name__)
  
@app.route("/")
def hello():
    return "Hello World!"
```

  很困惑@是做什么用的？究竟什么是装饰器？

  没啥特别的。装饰器只是一种接受函数（就是那个你用“@”符号装饰的函数）的函数，并返回一个新的函数。

  当你装饰一个函数，意味着你告诉Python调用的是那个由你的装饰器返回的新函数，而不仅仅是直接返回原函数体的执行结果。

  例子如下：

```py

# This is our decorator
def simple_decorator(f):
    # This is the new function we're going to return
    # This function will be used in place of our original definition
    def wrapper():
        print "Entering Function"
        f()
        print "Exited Function"

    return wrapper

@simple_decorator 
def hello():
    print "Hello World"

hello()
```