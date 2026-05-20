## Digital Clock Project after learning DOM

- Used
```javascript
setInterval(function(){
    let date = new Date();
    console.log(date.toLocaleTimeString());
    clock.textContent = date.toLocaleTimeString();
}, 1000)
```
to get the time
- Used HTML and CSS for the styling
- Check out [here](https://samy253.github.io/Digital-clock/)
