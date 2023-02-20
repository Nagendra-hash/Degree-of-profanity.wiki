## Assumptions 

* The tweets are stored in a text file, with one tweet per line.
* The set of racial slurs is provided as a Python set, with one slur per element.
* The degree of profanity is calculated as the number of racial slurs present in the tweet.

## Analyze the Python program

    $ pylint tweets.py


***
This command will analyze the code in tweets.py using pylint and provide a detailed report of any issues it finds. Here's an example of what the output might look like:

>************* Module tweets.  
>tweets.py:5:0: C0103: Constant name "racial_slurs" doesn't conform to UPPER_CASE naming style (invalid-name).  
>tweets.py:14:0: C0116: Missing function or method docstring (missing-function-docstring).
>tweets.py:14:0: W0613: Unused argument 'slurs' (unused-argument).
>tweets.py:23:4: C0200: Consider using enumerate instead of iterating with a range and len (consider-using-enumerate).
>
>------------------------------------------------------------------
>Your code has been rated at -3.33/10 (previous run: -3.33/10, +0.00)

The output shows that pylint has identified several issues with the code, including:   
* A constant name (racial_slurs) that doesn't conform to the recommended naming style. 
* A missing docstring for the calculate_profanity function. 
* An unused argument (slurs) in the calculate_profanity function. 
* A suggestion to use enumerate instead of iterating with a range and len in the calculate_profanity function.

> You can use this feedback to make improvements to your code and ensure that it follows best practices.
