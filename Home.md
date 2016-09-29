Welcome to the household_id_shortener wiki!

To look for any over-length IDs, in vim you can search like this (you can change to size or put minimum sizes, etc.):

/<hmis:HouseholdID>\d\{11,11}<\/hmis:HouseholdID>

count them in vim:
:%s/<hmis:HouseholdID>\d\{11,11}<\/hmis:HouseholdID>/gn