event json components:

1. title (string)
2. time (unix timestamp)
3. location: {latitude: (signed double),longitude: (signed double)}
4. headcount(optional): {min: (optional, int), max: (optional, int)}
   1. min = max if fixed number of people
   2. min is required if user entered sum for payment
   3. min <= max check
5. payment (double)
   1. this will always be the sume
   2. payment > 0 check
6. constraint (optional) {age:{min:(int),max:(int)}, gendercount:{male:(int), female:(int)}}
   1. age min <= max check
   2. if headcount min = max,  sums of gendercount = headcount; otherwise, min headcount <= sum of gendercount <= max headcount 



***

**Events Json for Single Payment:**
{"title": "xxx", "time": "xxx", "date": "xxx", "headcount": {"number":"xxx"}, "payment": "xxx", "location":{"latitude":"xxx", "longitude":"xxx"}, "constraints": [{"age":"xxx", "gender": "xxx", "number": "xxx"}, {"age":"xxx", "gender": "xxx", "number": "xxx"}.....]}

**Events Json for Sum Payment:**
{"title": "xxx", "time": "xxx", "date": "xxx", "headcount": {"min": "xxx", "max": "xxx"}, "payment": "xxx", "location":{"latitude":"xxx", "longitude":"xxx"}, "constraints": [{"age":"xxx", "gender": "xxx", "number": "xxx"}, {"age":"xxx", "gender": "xxx", "number": "xxx"}.....]}
