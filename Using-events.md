## Example

### Python Program
```python
app.emit('test_event', 1)
```

### JavaScript Page
```js
webview.event('test_event', (data) => {
    console.log(data);
});
```