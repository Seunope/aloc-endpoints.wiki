
## **Get Questions**

The '**GET**' request uses the following parameters in API calls '**subject**', '**type**' and '**year**'. Please note, for 'GET' API request, subject parameter is compulsory. For example `https://questions.aloc.ng/api/q?subject=chemistry`

### Sample parameters

**subject**: english, mathematics , commerce , accounting, biology , physics, chemistry, englishlit, government, crk, geography, economics, irk, civiledu, insurance, currentaffairs, history

**type**: utme, wassce, post-utme

**year**: 2001, 2002, 2003...

## **Report Questions**
There are cases where a particular question has typographical error in question or options, you can make a '**POST**' request to report question. You can also report wrong answer or poorly explained solution. For example   `https://questions.aloc.ng/api/r?subject=chemistry&question_id=238`

The supported parameters are '**subject**', '**question_id**', '**message**', '**full_name**', '**type**'. The compulsory parameters are 'subject' and 'question_id'

### Sample parameters
**subject**: english, mathematics , commerce , accounting, biology , physics, chemistry, englishlit, government, crk, geography, economics, irk, civiledu, insurance, currentaffairs, history

**type**: 
* Question => 1
* Option A => 2
* Option B => 3
* Option C => 4
* Option D => 5
* Answer => 6
* Solution => 7

For example if I want to report a question, i make the post API call like this
`https://questions.aloc.ng/api/r?subject=chemistry&question_id=23&type=1`

Report option B
`https://questions.aloc.ng/api/r?subject=chemistry&question_id=23&type=3`

**message** : 
Example => "_Hope_ was spelt wrongly in this question"<br>
        => "I totally disagree, the answer to the question is A because..."

`https://questions.aloc.ng/api/r?subject=chemistry&question_id=23&message="the answer you provided is wrong"`
