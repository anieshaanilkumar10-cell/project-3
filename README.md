# project-3
#include <stdio.h>

int sumArray(int arr[], int n) {
    // Base case: if the array is empty (n = 0), return 0
    if (n == 0) {
        return 0;
    }

    // Recursive case: add the first element to the sum of the rest of the array
    return arr[0] + sumArray(arr + 1, n - 1);
}

int main() {
    int arr[] = {1, 2, 3, 4, 5};
    int n = sizeof(arr) / sizeof(arr[0]);

    printf("Sum of array elements: %d\n", sumArray(arr, n));

    return 0;
}


