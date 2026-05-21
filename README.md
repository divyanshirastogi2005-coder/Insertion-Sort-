# Insertion-Sort-
def insertion_sort(arr):
    n = len(arr)
    print(f"Initial Array: {arr}\n" + "-"*30)
    
    for i in range(1, n):
        key = arr[i]
        j = i - 1
        
        # Shift elements of arr[0..i-1] that are greater than key
        while j >= 0 and arr[j] > key:
            arr[j + 1] = arr[j]
            j -= 1
        arr[j + 1] = key
        
        print(f"Pass {i} (Inserted Key {key}): {arr}")

# Execute trace
test_array = [77, 33, 44, 11]
insertion_sort(test_array)
