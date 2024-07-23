# Example

## Python
```python
def test_function(arg1):
    print(arg1)

app.bind(test_function)
```

## C++
```c++
app.bind("asyncHelloWorld", []() -> void {
    std::cout << "Hello world!" << std::endl;
});
```

## JavaScript Page
```js
function test_call() {
    webview.invoke('test_function', 1);
}
```

