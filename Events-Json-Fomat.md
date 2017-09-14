event json components:

1. title (string)
2. time (unix timestamp)
3. location: {latitude: (signed double),longitude: (signed double)}
4. headcount(optional): {min: (optional, int), max: (optional, int)}
   1. min = max if fixed number of people
   2. min is required if user entered sum for payment
   3. min <= max check
5. payment (double)
   1. this will always be the sum!
   2. payment > 0 check

6. constraints (optional) 

```   
    {
        "1": {age:{min: (int), max:(int), headcount:(int)}}
        "2": {age:{min: (int), max:(int), headcount:(int)}}
        "3": {gender:{true:(int), false:(int)}}
        ...
    }
```
Some Modification
```   
    {
        "1", optional: {age_min: (int, optional), age_max:(int, optional), gender:(bool, optional), headcount:(int)}
        "2", optional: {age_min: (int, optional), age_max:(int, optional), gender:(bool, optional), headcount:(int)}
        "3", optional: {age_min: (int, optional), age_max:(int, optional), gender:(bool, optional), headcount:(int)}
        ...
    }
```


   1. age min <= max check
   2. can only have 1 gender constraint
   3. multiple age constraints cannot have any overlap
   4. sum of age or gender headcount <= max headcount

Change: only 1 & 4 applies

***

