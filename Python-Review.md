Welcome to the Computational-Physics wiki!

We made this function. 


```python
def lucky_num(test_number):
  if test_number > 10:
    print("Rejected, number is greater than 10")
    return 99
# if number is less than 1, then reject input
  elif test_number <1:
    print("Rejected, number is less than 1")
    return -99
# if the user enters 7, print "lucky guess"
  elif test_number ==7:
    print("lucky guess")
    return 1
# for all other numbers, print "not correct - better luck next time!"
  else:
    print("Not correct - better luck next time!")
    return 0