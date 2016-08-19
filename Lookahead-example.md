Overlapping:
findall(r'\w\w', "hello")
>>> m = re.findall(r'(\w\w)', "hello")
>>> m
['he', 'll']

Here it starts from 'hello' & first matches 'he' and then moves to llo and matches 'll' whereas what we needed is 'he', 'el', 'll', 'lo' <- this is called overlapping matches

This can be done only by lookahead assertion, before that lets see some example of the lookahead assertion matches
Regular one:
>>> m = re.findall(r'aswin(?=sivasub)',"aswinsivasub")
>>> m
['aswin']
what we are telling is match aswin only if its followed by sivasub

If we have group insided the lookahead assertion
>>> m = re.findall(r'aswin(?=(sivasub))',"aswinsivasub")
>>> m
['sivasub']
In the above example same rules apply as above but match returns the pattern inside lookahead assertion (ie, (?=<>)
 
The above logic is used for the overlapping matches
>>> m = re.findall(r'(?=(\w\w))', "hello")
>>> m
['he', 'el', 'll', 'lo']
Match anything that is followed by \w\w, since we have defined a group inside the lookahead assertion it returns the matched pattern(i.e.\w\w)

>>> m = re.findall(r'()(?=(\w\w))', "hello")
>>> m
[('', 'he'), ('', 'el'), ('', 'll'), ('', 'lo')]
>>>