# Bubble Sort Implementation in ruby
Bubble sort is one of the simplest sorting algorithms. It works by repeatedly stepping through the list to be sorted, comparing each pair of adjacent elements, and swapping them if they are in the wrong order. The process repeats until no more swaps are needed, indicating that the list is sorted.

Steps of Bubble Sort:
1. Start with the first element of the array.

2. Compare it with the next element.
* If the first element is greater than the second, swap them.
* If not, move to the next pair of elements.

3. Continue this process for all elements in the array.
* After the first pass, the largest element "bubbles up" to its correct position at the end of the array.

4. Repeat the process for the remaining unsorted portion of the array, ignoring the last sorted elements.

Example:

```ruby
# Given Array

array = [59,4,6,4,3,2,99,76,56,34,121, 65,79]

# Define the length of array explicitly

n = array.length

# iterations
for i in 0...(n-1) do
  swapped = false
  for j in 0...(n-i-1) do 
    if array[j] > array[j+1]
      array[j], array[j+1] = array[j+1], array[j]
      swapped = true
    end
  end
  break unless swapped
end
```

The resulting will array will be:

```ruby
[2, 3, 4, 4, 6, 34, 56, 59, 65, 76, 79, 99, 121]
```

