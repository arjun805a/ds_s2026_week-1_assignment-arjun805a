# Week 2 README Template

## Summary
This assignment implements several helper functions to manage a Harbor Rescue Inventory system. The functions perform tasks like retrieving items from a list, searching for supplies, counting occurrences, and creating modified lists. It focuses on practicing list operations such as indexing, slicing, and iteration. The goal is to understand how to manipulate and analyze data stored in lists efficiently.

## Approach

- `mission_snapshot`  
  Returns the first and last items in the list using indexing.  
  If the list is empty, it returns `(None, None)`.

- `cargo_window`  
  Uses slicing to return a portion of the list starting from a given index and up to a given size.  
  Returns an empty list if the start index is invalid or size is not positive.

- `first_supply_index`  
  Iterates through the list using a loop and returns the index of the first occurrence of the target.  
  Returns `-1` if the target is not found.

- `supply_report`  
  Loops through the list to count how many times the target appears and tracks the first index where it occurs.  
  Returns `(count, first_index)`.

- `priority_load` (stretch)  
  Creates a new list by adding the urgent item at the beginning and keeps the original list unchanged.

## Complexity reasoning

| Function | Time complexity | Why |
|----------|----------------|-----|
| `mission_snapshot` | O(1) | Accessing first and last elements takes constant time |
| `cargo_window` | O(k) | Slicing copies up to `k` elements |
| `first_supply_index` | O(n) | May scan entire list |
| `supply_report` | O(n) | Iterates through full list |
| `priority_load` | O(n) | Copies all elements into new list |

## Edge-case checklist

- [x] empty list  
- [x] one-item list  
- [x] target missing  
- [x] repeated values  
- [x] slice goes past end  
- [x] size is zero  
- [x] size is negative  
- [x] original list unchanged in `priority_load`  

## Assistance / Sources

- **ChatGPT**  
  Helped explain functions, write logic, and structure the README.

- **Course materials / lecture notes**  
  Provided understanding of list operations, slicing, and time complexity.mit