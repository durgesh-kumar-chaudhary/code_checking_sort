def check_sort(arr):  # python code for checking if array is sorting or not ,not using duplicates 
    for i in range(len(arr)-1):
        if arr[i+1]<=arr[i]:
            return False
    return True  
arr=[1,2,3,6,5]
print(check_sort(arr))
