## Example

### Python
```python
app.emit('test_event', 1)
```

### JavaScript Page
```js
webview.bind('test_event', (data) => {
    console.log(data);
});
```