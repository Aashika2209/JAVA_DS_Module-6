# EX 1 You’re creating a health monitoring device which stores several sensor readings in an array. To determine the minimum value (e.g., lowest heartbeat), implement a recursive method.
## DATE:
## AIM:
To write a JAVA program To determine the minimum value (e.g., lowest heartbeat), implement a recursive method.

## Algorithm

1. Start the program.
2. Declare and initialize an array with sensor readings.
3. Create a recursive method to find the minimum element in the array.
4. Compare the current element with the minimum value of the remaining elements.
5. Display the minimum value and stop the program.   

## Program:
```
/*
Program To determine the minimum value (e.g., lowest heartbeat), implement a recursive method.
Developed by: AASHIKA JAIN . G
RegisterNumber:   212224110001
*/

class Main {

    static int findMin(int arr[], int n) {

        if (n == 1) {
            return arr[0];
        }

        return Math.min(arr[n - 1], findMin(arr, n - 1));
    }

    public static void main(String args[]) {

        int arr[] = {75, 82, 68, 90, 72};

        int min = findMin(arr, arr.length);

        System.out.println("Minimum value is: " + min);
    }
}
```

## Output:

<img width="1458" height="667" alt="image" src="https://github.com/user-attachments/assets/8a2948b7-b1f2-4671-9e10-72b54e3a6f77" />


## Result:
Thus the JAVA prograM ti find the minimum value (e.g., lowest heartbeat), implement a recursive method has implemented successfully
