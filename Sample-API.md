## **Get Access Token**
Create a free account at https://questions.aloc.com.ng  On your dashboard, retrieve Access Token that will be attached to each API call.

A sample Access Token should look like this `ALOC-78bfe77b49fb3e407bf8`

A complete example
  
 `fetch("https://questions.aloc.com.ng/api/v2/q?subject=chemistry",
    {
        headers: {
          'Accept': 'application/json',
          'Content-Type': 'application/json',
          'AccessToken': 'ALOC-78bfe77b49fb3e407bf8'
        },
        method: "GET",
    })
    .then(function(res){ console.log(res) })
    .catch(function(res){ console.log(res) })`

## **API call Examples**

Get a question

![ALOC API Sample](https://camo.githubusercontent.com/ea808b70e6053d8070cf6b75f294d0edcc7f1c9bbc7ee04fdfc00d73dead16fc/68747470733a2f2f616c6f632e6e672f61737365742f696d616765732f6f74686572732f616c6f632d6170692d73616d706c652e706e67)

**NOTE: Always add Access Token as shown above in each API call** 


https://questions.aloc.com.ng/api/v2/q?subject=chemistry

Get many questions (returns 40 by default)

https://questions.aloc.com.ng/api/v2/m?subject=chemistry

Get many questions (limit 120)

https://questions.aloc.com.ng/api/v2/m/100?subject=chemistry

Get several questions (limit 40)

https://questions.aloc.com.ng/api/v2/q/7?subject=chemistry

https://questions.aloc.com.ng/api/v2/q/25?subject=chemistry

Get a question by year

https://questions.aloc.com.ng/api/v2/q?subject=chemistry&year=2005

Get a question by exam type

https://questions.aloc.com.ng/api/v2/q?subject=chemistry&type=utme

Get a question by type and year

https://questions.aloc.com.ng/api/v2/q?subject=chemistry&year=2010&type=utme

Get question by id and subject

https://questions.aloc.com.ng/api/v2/q-by-id/1?subject=chemistry

For more detailed examples visit https://questions.aloc.com.ng