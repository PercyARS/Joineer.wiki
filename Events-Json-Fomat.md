event json components:

- title (string)
- host (array of user_ids)
- time 
   - {starttime: (long), endtime: (optional, long)}
   - starttime must be in the future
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

```
root_parser.add_argument('host_id', required=True, type=str, action='append')
root_parser.add_argument('time', required=True, type=dict)
root_parser.add_argument('location', required=True, type=dict)
root_parser.add_argument('headcount', required=False, type=dict)
root_parser.add_argument('payment', required=True, type=float)
root_parser.add_argument('constraint', required=False, type=dict, action='append')


location_parser = reqparse.RequestParser()
location_parser.add_argument('latitude', type=float, required=True, location='location')
location_parser.add_argument('longitude', type=float, required=True, location='location')
#TODO: nested_one_args = location_parser.parse_args(req=root_args)

time_parser = reqparse.RequestParser()
time_parser.add_argument('starttime', type=int, required=True, location='time')
time_parser.add_argument('endtime', type=int, required=False, location='time')

headcount_parser = reqparse.RequestParser()
headcount_parser.add_argument('min', type=int, required=False, location='headcount')
headcount_parser.add_argument('max', type=int, required=False, location='headcount')

constraint_parser = reqparse.RequestParser()
constraint_parser.add_argument('age_min', type=int, required=False, location='constraint')
constraint_parser.add_argument('age_max', type=int, required=False, location='constraint')
constraint_parser.add_argument('gender', type=bool, required=False, location='constraint')
constraint_parser.add_argument('headcount', type=int, required=True, location='constraint')
```