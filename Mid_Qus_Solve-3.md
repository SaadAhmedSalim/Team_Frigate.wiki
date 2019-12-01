## @package pyexample
#  Documentation for this module.
#
#  More details.

## Documentation for a class.
#
#  This is brief description for class Math.
class Math:

    ## A constructor called math.
    def math():
    ## Print that this constructor is non parametrized.
        print("This is non parametrized constructor")
    ## A class variable called p2 which prints "This is non parametrized constructor".
    p2 = math()

    ## Documentation for a method called Prime number checking.
    #  @param prime is boolean return type.
    def primeNumberChecking(prime):

        if (prime==1):
    ## Checking the condition (prime==1) if it is 1 then return false because 1 is not a prime number.
            return False
        elif (prime==2):
    ## Checking the condition (prime==2) if it is 2 then return true because 2 is a prime number.
            return True;
        else:
    ## Then it checks to see if the number is divisible by any number between 2 and the number you're checking.
            for x in range(2,prime):
    ## Checking the condition (prime % x==0) If it is divisible, then the number is not a prime number.
                if(prime % x==0):
                    return False
    ## If it is not divisible then the number is a Prime Number and it returns true.
            return True

    ## A class variable called primeCheckingTest which prints the results in boolean.
    primeCheckingTest = primeNumberChecking(23)
    print(primeCheckingTest)


    ## Documentation for a method called maximumElement.
    #  @param arr is an array of integers and
    #  @param n is the size of the array.
    def maximumElement(arr,n):

    ## Initialize maximum element in array index 0.
    int max = arr[0]

    ## Traverse array elements from second
    # and compare every element with
    # current max.
        for i in range(1, n):
            if arr[i] > max:
                max = arr[i]
        return max

    ## Define an array with any numbers of elements condition all elements must be integers
    array = [10, 324, 23, 345, 567, 888, 45, 457]

    ## A class variable named n1 which identifies the length of the array.
        n1 = len(array)

    ## A class variable named p3 which
    #  which returns the maximum elements of the array
    #  and also the length of that array.
        p3 = maximumElement(array,n1)
        ## Print the p3.
    print ("Largest in given array is",p3)
