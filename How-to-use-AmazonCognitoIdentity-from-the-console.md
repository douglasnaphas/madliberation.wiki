```javascript
var script = document.createElement('script');
script.type = 'text/javascript';
script.src = './amazon-cognito-auth.min.js';
document.head.appendChild(script);

// same in one line
var script = document.createElement('script'); script.type = 'text/javascript'; script.src = './amazon-cognito-auth.min.js'; document.head.appendChild(script);
```

The above uses [this repo](https://github.com/aws/amazon-cognito-auth-js).