
Two pointers refers to two variables referring to different elements in a data structure (usually an  array or string). The idea is to iterate in a coordinated manner to solve problems more efficiently  instead of using nested loops.

Used to Find pairs / triplets / subarrays that match some condition and also in problems that can benefit from reducing O(n²) to O(n).

### Common strategies include
* Start-End - One pointer at start, one at end; move inward
* Slow-Fast - One slow pointer, one fast pointer
* Fixed + Runner - One pointer fixed, other scans ahead

### Example
Check if an array has two elements that sum to a given target.  
int[] arr = {1, 2, 4, 7, 11}; int target = 9;

Without two pointer :  
``
    for (int i = 0; i < arr.length; i++) {  
    for (int j = i + 1; j < arr.length; j++) {  
    if (arr[i] + arr[j] == target) {  
    return true;  
    } 
    }  

With two pointer  

    int left = 0;
    int right = arr.length-1;
    while(left<right)
    {
    int sum = arr[left]+ arr[right];
    
    if(sum ==target)
    {
    return true;
    }
    else if(sum<target)
    left++;
    else right--;
    }
