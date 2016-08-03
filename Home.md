# Home

Below you will find as many documents/help for using exchange web service api for NodeJS

##Example
### Sending e-mail to a recipient(e-mail address)
```javascript
var ews = require("exchange-web-service");
ews.config('username', 'password', 'https://mail.example.com/Ews/Exchange.asmx', 'domain');
ews.sendMail('email@example.com', 'MySubject', 'My Body Text');
```
>If email is sent successfully, a success message will be returned in console (this functionality will be changed >in future release). In case of error, error message with error status code will be returned in console (this      >functionality will be changed to more sophisticated way with event raise soon) 

The above method uses CreateItem method of EWS API. More detailed information can be found [here](https://msdn.microsoft.com/en-us/library/office/aa566468(v=exchg.150).aspx)

