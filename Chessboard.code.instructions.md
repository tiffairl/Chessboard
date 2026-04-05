"""It has to be in a range 1 to 64"""

def square(number):
    
    if number < 1 or number > 64:
        raise ValueError("square must be between 1 and 64")
    return 2 ** (number - 1)


def total():
    """Any number you use, in the range"""
    return sum(square(any_number)for any_number in range (1, 65))

any_number=3
