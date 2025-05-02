**Our code is:**
```
public class Average {

     public int average(int k, int[] list){

                  int average = 0;
                  int n = Math.min(k, list.length);
                  if( n > 0) {
                              for(int i = 0 ; i < n; i++){
                                          average += list[i];
                              }
                              average = average/n;
                  }
                  return average;
      }
}
```
### A. Function analysis
Analyzing this code we can understand that the Average function calculates the average of the first k elements in an integer array list. It also handles the cases where k is larger than the array length by using the minimum of k and the array length as the number of elements to average. The function also handles if the minimum value is 0 or negative with the line if( n > 0), the function returns 0 without performing any calculations.

### B, C, & D. Test case
```

public class AverageTest {
    
    // Functional test case
    @Test
    public void testBasicAverageCalculation() {
        Average avg = new Average();
        int[] numbers = {10, 20, 30, 40, 50};
        int result = avg.average(3, numbers);
        assertEquals(20, result); // (10 + 20 + 30) / 3 = 20
    }
    
    // Partition test cases with specific and identifiable naming conventions
    
    @Test
    public void testKLessThanArrayLength() {
        Average avg = new Average();
        int[] numbers = {5, 10, 15, 20, 25};
        int result = avg.average(3, numbers); // Should use first 3 elements: 5, 10, 15
        assertEquals(10, result); // (5 + 10 + 15) / 3 = 10
    }
    
    @Test
    public void KEqualsArrayLength() {
        Average avg = new Average();
        int[] numbers = {5, 10, 15};
        int result = avg.average(3, numbers); // Should use all elements
        assertEquals(10, result); // (5 + 10 + 15) / 3 = 10
    }
     
    @Test
    public void KGreaterThanArrayLength() {
        Average avg = new Average();
        int[] numbers = {5, 10, 15};
        int result = avg.average(5, numbers); // Should use all elements despite k being larger
        assertEquals(10, result); // (5 + 10 + 15) / 3 = 10
    }
    
    @Test
    public void EmptyArray() {
        Average avg = new Average();
        int[] numbers = {};
        int result = avg.average(3, numbers);
        assertEquals(0, result); // Should return 0 for empty array
    }
    
    @Test
    public void NegativeK() {
        Average avg = new Average();
        int[] numbers = {5, 10, 15};
        int result = avg.average(-2, numbers);
        assertEquals(0, result); // Should return 0 when k is negative
    }
    
    @Test
    public void NegativeNumbers() {
        Average avg = new Average();
        int[] numbers = {-5, -10, -15};
        int result = avg.average(3, numbers);
        assertEquals(-10, result); // (-5 + -10 + -15) / 3 = -10
    }
    
    @Test
    public void MixedNumbers() {
        Average avg = new Average();
        int[] numbers = {-10, 0, 10};
        int result = avg.average(3, numbers);
        assertEquals(0, result); // (-10 + 0 + 10) / 3 = 0
    }
    
    // Boundary value test cases
    
    @Test
    public void KIsZero() {
        Average avg = new Average();
        int[] numbers = {5, 10, 15};
        int result = avg.average(0, numbers);
        assertEquals(0, result); // Should return 0 when k = 0
    }
    
    @Test
    public void KIsOne() {
        Average avg = new Average();
        int[] numbers = {5, 10, 15};
        int result = avg.average(1, numbers);
        assertEquals(5, result); // Should return first element when k = 1
    }
    
    @Test
    public void EmptyArrayBoundary() {
        Average avg = new Average();
        int[] numbers = {};
        int result = avg.average(3, numbers);
        assertEquals(0, result); // Should return 0 for empty array
    }
    
    // Integer division edge cases
    
    @Test
    public void IntDivision() {
        Average avg = new Average();
        int[] numbers = {1, 2, 3, 4};
        int result = avg.average(3, numbers);
        assertEquals(2, result); // (1 + 2 + 3) / 3 = 2 (not 2.0)
    }
    
    @Test
    public void TruncationDivision() {
        Average avg = new Average();
        int[] numbers = {1, 2};
        int result = avg.average(2, numbers);
        assertEquals(1, result); // (1 + 2) / 2 = 1.5, truncated to 1
    }
    
    // Edge case for integer overflow
    
    @Test
    public void PotentialOverflow() {
        Average avg = new Average();
        int[] numbers = {Integer.MAX_VALUE, Integer.MAX_VALUE};
        int result = avg.average(2, numbers);
        // Test might fail due to overflow
        assertEquals(Integer.MAX_VALUE, result);
    }
   
    @Test
    public void NegativeOverflow() {
        Average avg = new Average();
        int[] numbers = {Integer.MIN_VALUE, -1};
        // This should trigger the negative overflow check
        int result = avg.average(2, numbers);
        assertEquals(Integer.MAX_VALUE, result);
    }
}
```

### E.
Code is uploaded in the code section of this repository as HW3.zip

### F. Test case recordings.
The only failures that happened were with the final test case:
```
@Test
    public void testPotentialOverflow() {
        Average avg = new Average();
        int[] numbers = {Integer.MAX_VALUE, Integer.MAX_VALUE};
        int result = avg.average(2, numbers);
        // This test might fail due to overflow - depends on implementation
        assertEquals(Integer.MAX_VALUE, result);
    }
and
@Test
    public void testNegativeOverflowDetection() {
        Average avg = new Average();
        int[] numbers = {Integer.MIN_VALUE, -1};
        // This should trigger the negative overflow check
        int result = avg.average(2, numbers);
        assertEquals(Integer.MAX_VALUE, result);
    }

```
This happened because adding two max value integers would cause an overflow in Java. The Integer.MAX_VALUE
we use is equal to 2,147,483,647, and when you add two of these together is exceeds the maximum value an int in Java can hold. Additionally in the negative test, the failure is caused by our actual result being 1073741823 due to overflow while our expected result would be 2147483647.
To fix the issue we need to implement a method of overflow handling both positive and negative overflow to our main implementation.
Which would look like this
```
public class Average {
    public int average(int k, int[] list) {
        int sum = 0;
        int n = Math.min(k, list.length);
        if (n > 0) {
            for (int i = 0; i < n; i++) {
                // Check for overflow before adding
            	if (list[i] > 0 && sum > Integer.MAX_VALUE - list[i]) {
            	    return Integer.MAX_VALUE;
            	} else if (list[i] < 0 && sum < Integer.MIN_VALUE - list[i]) {
            	    return Integer.MAX_VALUE;
            	}
                sum += list[i];
            }
            return sum / n;
        }
        return 0;
    }
}
```

### G. Code Coverage
Using the Eclipse IDE the code coverage passed at 100% with the revision made to the implementation.
![](https://drive.google.com/uc?export=view&id=1hAM6cPRl7VbzUECpCfAUORpPFh3_Fwt7)
