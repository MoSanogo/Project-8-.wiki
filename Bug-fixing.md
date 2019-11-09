Following list presents bugs and the way they were corrected:
* in controller.js:

Found 
`Controller.prototype.adddItem`

replaced with   

`Controller.prototype.addItem`
* in store.js:
This bug is not a bug in itself but when left without a fix ,it can cause duplicated ID and then the bad behavior of the app.

Found
`  for (var i = 0; i < 6; i++) {
    newId += charset.charAt(Math.floor(Math.random() * charset.length));
  }`

replaced with    

`for (var i = 0; i < 6; i++) {
     		newId += charset.charAt(Math.floor(Math.random() * charset.length)) +"${Date.now()}";
		}`