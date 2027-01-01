nums =[-5, -2, -10, -1, -7]
smallest = nums[0]
smallest_index = 0


for i in range(len(nums)):
    if nums[i] < smallest:
        smallest = nums[i]
        smallest_index = i


print("Largest: ",smallest)
print("Index: ",smallest_index)
