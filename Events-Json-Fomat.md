event json components:

- title (string)
- host (array of user_ids)
- time 
   - {starttime: (long), endtime: (optional, long)}

- location
   - {latitude: (signed double),longitude: (signed double)}

- headcount(optional): {min: (optional, int), max: (optional, int)}
   1. min = max if fixed number of people
   2. min is required if user entered sum for payment
   3. min <= max check
- payment (double)
   1. this will always be the sum!
   2. payment > 0 check

- constraints (optional) 

```   
    [
        {age_min: (int, optional), age_max:(int, optional), gender:(bool, optional), headcount:(int)}
        {age_min: (int, optional), age_max:(int, optional), gender:(bool, optional), headcount:(int)}
        {age_min: (int, optional), age_max:(int, optional), gender:(bool, optional), headcount:(int)}
        ...
    ]
```


   1. age min <= max check
   2. sum of all headcounts <= max headcount

***

