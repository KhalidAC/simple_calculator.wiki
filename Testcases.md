
***
# TestCases

1. Computing the logarithm of 0 (i.e log(0))
* **Expectation**: Error/Does not Exist
* **Result**: Main screen displays "Does not Exist" 

2. Square root of the number 256
* **Expectation**: sqrt(256) = 16
* **Result**: sqrt(256) = 16

3. Ability to square a fairly large number such as 15000
* **Expectation**: Valid answer
* **Result**: 2.25e8

4. Enter the application, click 'Sci', return to Basic, click 'Sci', return to basic
* **Expectation**: Application should be in the Basic layout activity
* **Result**: Application is in the starting layout(Basic calculator)

5. Pressing an operation button while screen is empty
* **Expectation**: Application should remain in its previous state ready for number input
* **Result**: application crashes

6. Computing an operation using the decimal
* **Expectation**: Calculator will compute the app
* **Result**: 5.3*2 = 10.6

7. Use of negative numbers
* **Expectation**: App will calculate desired input
* **Result**: Application crashes *see test number 5

8. Application can display negative numbers
* **Expectation**: An operation such as 4-7 should result in (-3)
* **Result**: 4-7 = (-3) 

***
