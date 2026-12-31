# Java-Stream-Interview-questions-

1. Java stream string to char count

import java.util.*;
import java.util.function.Function;
import java.util.stream.Collectors;

public class Main {
    public static void main(String[] args) {
        String str = "programming";

        Map<Character, Long> map = str.chars()
                .mapToObj(c -> (char) c)
                .collect(Collectors.groupingBy(
                        Function.identity(),
                        Collectors.counting()
                ));

        System.out.println(map);
    }
}



2. first non-repeating character using Java Streams

import java.util.*;
import java.util.function.Function;
import java.util.stream.Collectors;

class Solution {
    public static Character firstNonRepeating(String s) {

        Map<Character, Long> map = s.chars()
                .mapToObj(c -> (char) c)
                .collect(Collectors.groupingBy(
                        Function.identity(),
                        LinkedHashMap::new,
                        Collectors.counting()
                ));

        return map.entrySet()
                .stream()
                .filter(entry -> entry.getValue() == 1)
                .map(Map.Entry::getKey)
                .findFirst()
                .orElse(null);
    }

    public static void main(String[] args) {
        System.out.println(firstNonRepeating("programming")); // p
    }
}

3. count character frequency from a string using Java streams,

import java.util.*;
import java.util.stream.*;

public class Main {
    public static void main(String[] args) {

        String name = "Gourab Banik";

        Map<Character, Long> charCountMap =
                name.toLowerCase()
                    .chars()                    // IntStream of characters
                    .mapToObj(c -> (char) c)    // convert int to Character
                    .filter(c -> c != ' ')      // ignore spaces
                    .collect(Collectors.groupingBy(
                            c -> c,
                            Collectors.counting()
                    ));

        System.out.println(charCountMap);
    }
}

Or 

import java.util.*;
import java.util.stream.*;

public class Main {
    public static void main(String[] args) {

        String name = "Gourab Banik";

        Map<Character, Long> charCountMap =
                Arrays.stream(name.split(" "))   // split by space
                      .map(String::toLowerCase)  // lowercase each word
                      .flatMap(word ->
                              word.chars().mapToObj(c -> (char) c)
                      )
                      .collect(Collectors.groupingBy(
                              c -> c,
                              Collectors.counting()
                      ));

        System.out.println(charCountMap);
    }
}

4. Sort distinct number using stream

import java.util.*;
import java.util.stream.*;

public class Main {
    public static void main(String[] args) {

        int[] arr = {5, 3, 1, 2, 3, 5, 4, 2};

        List<Integer> result =
                Arrays.stream(arr)
                      .distinct()
                      .sorted()
                      .boxed()
                      .collect(Collectors.toList());

        System.out.println("Sorted Distinct Numbers:");
        System.out.println(result);
    }
}

5. Reverse Order


import java.util.*;
import java.util.stream.*;

public class Main {

    public static void main(String[] args) {

        int[] arr = {5, 3, 1, 2, 3, 5, 4, 2};

        List<Integer> result =
                Arrays.stream(arr)          // IntStream
                      .boxed()              // convert int -> Integer
                      .distinct()           // remove duplicates
                      .sorted(Comparator.reverseOrder()) // sort descending
                      .collect(Collectors.toList());

        System.out.println("Reverse Sorted Distinct Numbers:");
        System.out.println(result);
    }
}

6. filter even numbers from a list using the Stream API and Lambdas

public class FilterEvenNumbers {
    public static void main(String[] args) {
        
        // 1. Create a list of integers
        List<Integer> numbers = Arrays.asList(1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 24);

        // 2. Use Stream API to filter even numbers
        List<Integer> evenNumbers = numbers.stream()
            .filter(n -> n % 2 == 0)      // Lambda condition for even numbers
            .collect(Collectors.toList()); // Collect results back into a list

        // 3. Print the result
        System.out.println("Even Numbers: " + evenNumbers);
    }
}

7. convert a list of strings to uppercase using the Java 8 Stream API

public class ConvertToUppercase {
    public static void main(String[] args) {
        // Create the initial list
        List<String> words = Arrays.asList("Java", "spring", "Oracle");

        // Convert each string to uppercase using Stream API
        List<String> upperWords = words.stream()
            .map(String::toUpperCase)     // Transformation step
            .collect(Collectors.toList()); // Collection step

        // Print the result
        System.out.println(upperWords); // Output: [JAVA, SPRING, ORACLE]
    }
}

8. maximum value in a list of integers using the Java 8 Stream API.

   public class MaxValueFinder {
    public static void main(String[] args) {
        // 1. Initialize the list
        List<Integer> numbers = Arrays.asList(10, 50, 30, 45, 88);

        // 2. Find max value using Stream API
        Optional<Integer> maxValue = numbers.stream()
            .max(Integer::compareTo); // Compare elements to find the largest

        // 3. Print the result
        // The Optional will print as Optional[88]
        System.out.println("Maximum Value: " + maxValue);
        
        // To get just the number, you can use:
        // maxValue.ifPresent(max -> System.out.println("Max is: " + max));
    }
}

9. group a list of strings by their character length using the Java 8 Stream API

public class GroupByStringLength {
    public static void main(String[] args) {
        // 1. Create a list of strings
        List<String> words = Arrays.asList("Apple", "Banana", "Pear", "Grape", "Kiwi", "Orange");

        // 2. Group strings by their length using Stream API
        Map<Integer, List<String>> groupedByLength = words.stream()
            .collect(Collectors.groupingBy(String::length));

        // 3. Print the resulting map
        System.out.println(groupedByLength);
        // Output:
        // {4=[Pear, Kiwi], 5=[Apple, Grape], 6=[Banana, Orange]}
        
    }
}

10. filter a list of strings to find words starting with the letter 'A' (both uppercase and lowercase) using the Java 8 Stream API.

public static void main(String[] args) {
        // 1. Create a list of words
        List<String> words = Arrays.asList("Amit", "Saurav", "Animesh", "Vikram", "Apple", "Banana", "Kiwi");

        // 2. Filter words starting with 'A' or 'a'
        List<String> startingWithA = words.stream()
            .filter(s -> s.startsWith("A") || s.startsWith("a"))
            .collect(Collectors.toList());

        // 3. Print the result using if-else logic
        if (!startingWithA.isEmpty()) {
            System.out.println("Words starting with A or a: " + startingWithA);
        } else {
            System.out.println("No words starting with A or a found.");
        }
        
        // Output:
        // Words starting with A or a: [Amit, Animesh, Apple]
    }

11. find duplicate elements in a list using the Java 8 Stream API.

import java.util.*;
import java.util.stream.Collectors;

public class FindDuplicates {
    public static void main(String[] args) {
        // 1. Create a list with duplicate numbers
        List<Integer> numbers = Arrays.asList(1, 2, 3, 4, 5, 6, 3, 4, 7, 8, 6);

        // 2. Use a Set to track seen elements
        Set<Integer> seen = new HashSet<>();

        // 3. Filter the stream for duplicates
        List<Integer> duplicates = numbers.stream()
            .filter(n -> !seen.add(n) na) // If add returns false, it's a duplicate
            .distinct()               // Ensure each duplicate is only listed once
            .collect(Collectors.toList());

        // 4. Print the result
        System.out.println("Duplicate Elements: " + duplicates);
        
        // Output:
        // Duplicate Elements: [3, 4, 6]
    }
}

12.  remove null values from a list of strings using the Java 8 Stream API.

import java.util.Arrays;
import java.util.List;
import java.util.stream.Collectors;

public class RemoveNullValues {
    public static void main(String[] args) {
        // 1. Create a list containing strings and null values
        List<String> words = Arrays.asList("Apple", null, "Banana", null, "Grape", "Kiwi", null);

        // 2. Filter out null values using Stream API
        List<String> nonNullWords = words.stream()
            .filter(word -> word != null) // Keep only non-null elements
            .collect(Collectors.toList());

        // 3. Print the result
        System.out.println("List after removing nulls: " + nonNullWords);
        
        // Output: // List after removing nulls: [Apple, Banana, Grape, Kiwi]
    }
}

13. flatten a list of lists into a single list of integers using the Java 8 Stream API.

import java.util.Arrays;
import java.util.List;
import java.util.stream.Collectors;

public class FlattenList {
    public static void main(String[] args) {
        // 1. Create individual lists
        List<Integer> list1 = Arrays.asList(1, 2, 3);
        List<Integer> list2 = Arrays.asList(4, 5, 6);
        List<Integer> list3 = Arrays.asList(7, 8, 9);

        // 2. Create a list of lists
        List<List<Integer>> listOfLists = Arrays.asList(list1, list2, list3);

        // 3. Flatten the list of lists using flatMap
        List<Integer> flattenedList = listOfLists.stream()
            .flatMap(List::stream)         // Flatten inner lists into a single stream
            .collect(Collectors.toList()); // Collect results into one list

        // 4. Print the result
        System.out.println("Flattened List: " + flattenedList);
        
        // Output:
        // Flattened List: [1, 2, 3, 4, 5, 6, 7, 8, 9]
    }
}


14. partition numbers into even and odd lists using the Java 8 Stream API

public class PartitionByEvenOdd {
    public static void main(String[] args) {
        // 1. Create a list of numbers
        List<Integer> numbers = Arrays.asList(1, 2, 3, 4, 5, 6, 7, 8, 9, 10);

        // 2. Partition numbers into even and odd
        Map<Boolean, List<Integer>> partitioned = numbers.stream()
            .collect(Collectors.partitioningBy(n -> n % 2 == 0));

        // 3. Extract and print the results
        List<Integer> evenList = partitioned.get(true);
        List<Integer> oddList = partitioned.get(false);

        System.out.println("Even List: " + evenList);
        System.out.println("Odd List: " + oddList);
        
        // Output:
        // Even List: [2, 4, 6, 8, 10]
        // Odd List: [1, 3, 5, 7, 9]
    }
}

15. frequency of elements (the number of times each word appears) in a list using the Java 8 Stream API.

public class WordFrequency {
    public static void main(String[] args) {
        // 1. Create a list of words with repetitions
        List<String> words = Arrays.asList("apple", "banana", "apple", "orange", "banana", "banana");

        // 2. Create a frequency map using Stream API
        Map<String, Long> frequencyMap = words.stream()
            .collect(Collectors.groupingBy(
                word -> word,           // Group by the word itself
                Collectors.counting()    // Count occurrences in each group
            ));

        // 3. Print the resulting map
        System.out.println("Element Frequencies: " + frequencyMap);
        
        // Output: // Element Frequencies: {orange=1, banana=3, apple=2}
    }
}

16. merge two lists into a single list using the Java 8 Stream API.

public class MergeLists {
    public static void main(String[] args) {
        // 1. Create two lists
        List<String> list1 = Arrays.asList("apple", "banana", "grape");
        List<String> list2 = Arrays.asList("orange", "kiwi", "pear");

        // 2. Merge lists using Stream.concat
        List<String> mergedList = Stream.concat(list1.stream(), list2.stream())
                                        .collect(Collectors.toList());

        // 3. Print the result
        System.out.println("Merged List: " + mergedList);
        
        // Output:
        // Merged List: [apple, banana, grape, orange, kiwi, pear]
    }
}

17. convert a list of integers into their square values using the Java 8 Stream API.

public class SquareList {
    public static void main(String[] args) {
        // 1. Create a list of integers
        List<Integer> numbers = Arrays.asList(2, 3, 4, 5, 6);

        // 2. Convert each number to its square using Stream API
        List<Integer> squareNumbers = numbers.stream()
            .map(n -> n * n)               // Transform each element: n squared
            .collect(Collectors.toList()); // Collect into a new list

        // 3. Print the result
        System.out.println("Squared Numbers: " + squareNumbers);
        
        // Output:
        // Squared Numbers: [4, 9, 16, 25, 36]
    }
}

18.  remove duplicate words from a list using the Java 8 Stream API.

    public class RemoveDuplicateWords {
    public static void main(String[] args) {
        // 1. Create a list with duplicate words
        List<String> words = Arrays.asList("apple", "banana", "apple", "orange");

        // 2. Remove duplicates using the distinct() method
        List<String> uniqueWords = words.stream()
            .distinct()                    // Keep only unique elements
            .collect(Collectors.toList()); // Collect into a new list

        // 3. Print the result
        System.out.println("Unique Words: " + uniqueWords);
        
        // Output:
        // Unique Words: [apple, banana, orange]
    }
}

19. first element of a list using the Java 8 Stream API.

    public class FirstElementFinder {
    public static void main(String[] args) {
        // 1. Create a list of words
        List<String> words = Arrays.asList("apple", "banana", "orange", "kiwi");

        // 2. Find the first element using findFirst()
        // findFirst() returns an Optional to handle empty list cases safely
        Optional<String> firstWord = words.stream().findFirst();

        // 3. Print the result if it exists
        firstWord.ifPresent(word -> System.out.println("First element: " + word));
        
        // Output:
        // First element: apple
    }
}

20. sum of all elements in a list of integers using the Java 8 Stream API.

    public class SumOfElements {
    public static void main(String[] args) {
        // 1. Create a list of integers
        List<Integer> numbers = Arrays.asList(2, 4, 6, 8, 10);

        // 2. Convert to IntStream and calculate sum
        int sum = numbers.stream()
            .mapToInt(Integer::intValue) // Unbox Integer to primitive int
            .sum();                      // Terminal operation to sum values

        // 3. Print the result
        System.out.println("Sum: " + sum);
        
        // Output:
        // Sum: 30
    }
}

Or

public class SumWithReducer {
    public static void main(String[] args) {
        // 1. Create a list of integers
        List<Integer> numbers = Arrays.asList(2, 4, 6, 8, 10);

        // 2. Calculate sum using reduce
        // 0 is the identity (starting value)
        // (a, b) -> a + b is the accumulator (adds each element to the running total)
        int sum = numbers.stream()
            .reduce(0, (a, b) -> a + b);

        // Alternatively, using a method reference:
        // int sum = numbers.stream().reduce(0, Integer::sum);

        // 3. Print the result
        System.out.println("Sum using Reducer: " + sum);
        
        // Output:
        // Sum using Reducer: 30
    }
}

21. Java 8 Stream API Interview Questions: Find Longest String in List Java 8 Stream API

public class LongestStringLengt {
    public static void main(String[] args) {
        // Initializing a list of strings 
        List<String> list = Arrays.asList("Apple", "Banana", "Grapefruit", "Kiwi");

        // Using Java 8 Stream API to find the maximum length 
        int longStrLength = list.stream()
                .mapToInt(String::length) // Mapping each string to its length
                .max()                    // Finding the maximum value
                .orElse(0);               // Returning 0 if the list is empty

        // Printing the result [00:03:23]
        System.out.println("Longest string length: " + longStrLength);
        
        // Output: Longest string length: 10
    }
}

22. Find the Second Highest Element in List using the Java 8

public class SecondHighestElement {
    public static void main(String[] args) {
        // Initializing the list of integers
        List<Integer> numbers = Arrays.asList(3, 8, 15, 10, 12, 25, 7);

        // Using Java 8 Stream API to find the second highest element
        Optional<Integer> secondHighestNum = numbers.stream()
                .sorted((a, b) -> b.compareTo(a)) // Sort in descending order
                .skip(1)                         // Skip the first (highest) element
                .findFirst();                    // Get the next element (second highest)

        // Printing the result if present
        secondHighestNum.ifPresent(System.out::println);
        
        // Output: 15
    }
}

23. Java 8 Stream API Interview Questions: Collect Odd Numbers into Set Using Java 8 Stream API

public class CollectOddNumbersToSet {
    public static void main(String[] args) {
        // Initializing a list of integers
        List<Integer> numbers = Arrays.asList(1, 2, 3, 4, 5, 6, 7, 8, 9, 10);

        // Using Java 8 Stream API to filter odd numbers and collect them into a Set
        Set<Integer> oddNumbers = numbers.stream()
                .filter(n -> n % 2 != 0)     // Filter condition for odd numbers
                .collect(Collectors.toSet()); // Collecting the result into a Set

        // Printing the result
        System.out.println(oddNumbers);
        
        // Output: [1, 3, 5, 7, 9]
    }
}

24. Check if All Elements in a List are Positive in Java 8 Stream

public class AllPositiveCheck {
    public static void main(String[] args) {
        // Initializing the list of integers
        List<Integer> numbers = Arrays.asList(5, 12, 18, 7, 28, 21);

        // Using Java 8 Stream API to check if all elements are positive
        boolean allPositive = numbers.stream()
                .allMatch(n -> n > 0); // Condition to check if number is greater than 0

        // Printing the result
        System.out.println("All positive? " + allPositive);
        
        // Scenario 1 Output: All positive? true
        
        // Scenario 2: Changing 12 to -12
        // List<Integer> numbersWithNegative = Arrays.asList(5, -12, 18, 7, 28, 21);
        // boolean allPositiveFalse = numbersWithNegative.stream().allMatch(n -> n > 0);
        // Output for Scenario 2: All positive? false
    }
}

25. Skip Elements in Java List with Stream API Java 8

public class SkipFirstThreeElements {
    public static void main(String[] args) {
        // Initializing a list of strings
        List<String> words = Arrays.asList("Apple", "Banana", "Orange", "Grape", "Kiwi");

        // Using Java 8 Stream API to skip the first three elements
        List<String> newList = words.stream()
                .skip(3)                   // Skips "Apple", "Banana", and "Orange"
                .collect(Collectors.toList());

        // Printing the result
        System.out.println(newList);
        
        // Output: [Grape, Kiwi]
    }
}


26.  Check if No Elements in List are Negative Using Java 8 Stream


public class NegativeNumbers {
    public static void main(String[] args) {
        // Initializing the list of integers
        List<Integer> numbers = Arrays.asList(1, 5, 10, 15);

        // Using Java 8 Stream API to check if NO elements are negative
        boolean noNegativeNumber = numbers.stream()
                .noneMatch(n -> n < 0); // Condition: none of the numbers are less than 0

        // Printing the result
        System.out.println("No negative numbers: " + noNegativeNumber);
        
        // Scenario 1 Output: No negative numbers: true
        
        // Scenario 2: If we change one number to negative (e.g., -5)
        // Output for Scenario 2: No negative numbers: false
    }
}

27. Find the Smallest Element in a List Using Java 8 Stream API

public class FindMinimum {
    public static void main(String[] args) {
        // Initializing the list of integers
        List<Integer> numbers = Arrays.asList(12, 45, 23, 5, 87, 9, 19);

        // Using Java 8 Stream API to find the minimum value
        Optional<Integer> min = numbers.stream()
                .min(Integer::compareTo); // Comparing elements to find the smallest

        // Printing the result if a value is present
        min.ifPresent(value -> System.out.println("Minimum number is: " + value));
        
        // Output: Minimum number is: 5
    }
}


28. Find Average Of Integer from List using the Java 8 Stream API

public class AverageOfList {
    public static void main(String[] args) {
        // Initializing the list of integers
        List<Integer> numbers = Arrays.asList(1, 2, 3, 4, 5, 6);

        // Using Java 8 Stream API to calculate the average
        double average = numbers.stream()
                .mapToInt(Integer::intValue) // Unboxing Integer to int
                .average()                   // Calculating the average
                .orElse(0.0);                // Default value if list is empty

        // Printing the result
        System.out.println("Average: " + average);
        
        // Output: Average: 3.5
    }
}

29. Filter Strings Containing a Specific Character from List

public class FilterStringsByCharacter {
    public static void main(String[] args) {
        // Initializing the list of strings
        List<String> words = Arrays.asList("apple", "banana", "grape", "kiwi", "orange");

        // Using Java 8 Stream API to filter words containing the character 'a'
        List<String> filteredWords = words.stream()
                .filter(word -> word.contains("a")) // Logic: check if word contains 'a'
                .collect(Collectors.toList());      // Collect results into a new list

        // Printing the result
        System.out.println(filteredWords);
        
        // Output with 'a': [apple, banana, grape, orange]
    }
}

30. Concatenate a List of Strings from List using Java 8 Stream

public class ConcatenateStrings {
    public static void main(String[] args) {
        // Initializing a list of strings
        List<String> words = Arrays.asList("Apple", "Banana", "Orange");

        // Using Java 8 Stream API to concatenate strings with a comma and space
        String concatenatedString = words.stream()
                .collect(Collectors.joining(", ")); // Joining strings with delimiter

        // Printing the result
        System.out.println(concatenatedString);
        
        // Output: Apple, Banana, Orange
    }
}

31. Collect Prime Numbers from a List using Java 8 Stream API

public class PrimeNumberCollector {
    
    // Method to check if a number is prime
    public static boolean isPrime(int num) {
        if (num <= 1) return false;
        if (num == 2) return true; // Special case for 2
        
        // Loop from 2 up to the square root of the number
        for (int i = 2; i <= Math.sqrt(num); i++) {
            if (num % i == 0) {
                return false; // Not a prime number
            }
        }
        return true; // Is a prime number
    }

    public static void main(String[] args) {
        // Initializing the list of integers
        List<Integer> numbers = Arrays.asList(2, 3, 4, 5, 6, 7, 8, 9, 10);

        // Using Java 8 Stream API to filter prime numbers
        List<Integer> primeNumbers = numbers.stream()
                .filter(PrimeNumberCollector::isPrime) // Using method reference to filter
                .collect(Collectors.toList());        // Collecting result into a list

        // Printing the result
        System.out.println("Prime numbers: " + primeNumbers);
        
        // Output: Prime numbers: [2, 3, 5, 7]
    }
}


32. Sort List of Strings by Length from List using Stream API

import java.util.Arrays;
import java.util.List;
import java.util.stream.Collectors;

public class SortByStringLength {
    public static void main(String[] args) {
        // Initializing the list of strings
        List<String> words = Arrays.asList("apple", "banana", "kiwi", "orange", "grape");

        // Using Java 8 Stream API to sort strings by their length
        List<String> sortedByLength = words.stream()
                .sorted((s1, s2) -> Integer.compare(s1.length(), s2.length())) // Custom comparator
                .collect(Collectors.toList());

        // Printing the result
        System.out.println("Sorted words by length: " + sortedByLength);
        
        // Output: Sorted words by length: [kiwi, apple, grape, orange, banana]
    }
}

33. Calculate Product of All Elements in List using Stream API

public class ProductOfList {
    public static void main(String[] args) {
        // Initializing the list of integers
        List<Integer> numbers = Arrays.asList(1, 2, 3, 4, 5);

        // Using Java 8 Stream API to calculate the product of all elements
        int product = numbers.stream()
                .reduce(1, (a, b) -> a * b); // Initial value 1, then multiplying a * b

        // Printing the result
        System.out.println("Product: " + product);
        
        // Output: Product: 120
    }
}


34. Find the Second smallest element in a list using Stream API

public class SecondSmallest {
    public static void main(String[] args) {
        // Initializing the list of integers
        List<Integer> numbers = Arrays.asList(3, 7, 2, 5, 9, 1, 6);

        // Using Java 8 Stream API to find the second smallest element
        Optional<Integer> secondSmallest = numbers.stream()
                .sorted()             // Step 1: Sort in ascending order (default)
                .skip(1)              // Step 2: Skip the first (smallest) element
                .findFirst();         // Step 3: Get the next element

        // Printing the result if present
        secondSmallest.ifPresent(System.out::println);
        
        // Output: 2
    }
}

35. Find Palindromic Strings in a List using Stream API

public class PalindromicString {
    public static void main(String[] args) {
        // Initializing the list of strings
        List<String> words = Arrays.asList("madam", "apple", "racecar", "banana", "level");

        // Using Java 8 Stream API to filter palindromic strings
        List<String> palindromes = words.stream()
                .filter(word -> word.equals(new StringBuilder(word).reverse().toString()))
                .collect(Collectors.toList());

        // Printing the result
        System.out.println("Palindromic words: " + palindromes);
        
        // Output: Palindromic words: [madam, racecar, level]
    }
}

36. Convert a List of Strings to a Set using Stream API in java 8

public class ConvertListToSet {
    public static void main(String[] args) {
        // Initializing a list of strings with duplicate elements
        List<String> words = Arrays.asList("apple", "banana", "grape", "orange", "banana");

        // Approach 1: Using the HashSet Constructor (as shown in the video)
        Set<String> wordSet = new HashSet<>(words);

        // Approach 2: Using Java 8 Stream API (Alternative for similar tasks)
        // Set<String> wordSetStream = words.stream().collect(Collectors.toSet());

        // Printing the result
        System.out.println("Word Set: " + wordSet);
        
        // Output: [banana, orange, apple, grape] (Order may vary)
    }
}

37. Find the Median Value in a List of Integers using Stream API

public class MedianValue {
    public static void main(String[] args) {
        // Initializing the list of integers
        List<Integer> numbers = Arrays.asList(1, 3, 5, 7, 9);

        // Step 1: Sort the numbers in ascending order using Stream API
        List<Integer> sortedNumbers = numbers.stream()
                .sorted()
                .collect(Collectors.toList());

        int size = sortedNumbers.size();
        double median;

        // Step 2: Calculate median based on whether the size is even or odd
        if (size % 2 == 0) {
            // Even size: Average of the two middle elements
            median = (sortedNumbers.get(size / 2 - 1) + sortedNumbers.get(size / 2)) / 2.0;
        } else {
            // Odd size: The middle element
            median = sortedNumbers.get(size / 2);
        }

        // Printing the result
        System.out.println("Median: " + median);
        
        // Output for [1, 3, 5, 7, 9]: Median: 5.0
        // Output for [1, 3, 5, 7, 9, 11]: Median: 6.0
    }
}

38. Generate List of First 10 Fibonacci Numbers using Stream API

public class FibonacciNumber {
    public static void main(String[] args) {
        int termNumber = 10; // Number of Fibonacci elements to generate

        // Using Java 8 Stream API to generate the Fibonacci series
        List<Integer> fibonacciNumbers = Stream.iterate(new int[]{0, 1}, t -> new int[]{t[1], t[0] + t[1]})
                .limit(termNumber)         // Limiting to first 10 terms
                .map(t -> t[0])            // Extracting the first element of each pair
                .collect(Collectors.toList());

        // Printing the result
        System.out.println(fibonacciNumbers);
        
        // Output for termNumber = 10: [0, 1, 1, 2, 3, 5, 8, 13, 21, 34]
    }
}


39.  Count Palindromes in a List using Stream API in Java

public class CountPalindromes {
    public static void main(String[] args) {
        // Initializing the list of strings
        List<String> words = Arrays.asList("madam", "apple", "racecar", "banana", "level");

        // Using Java 8 Stream API to count palindromic strings
        long count = words.stream()
                .filter(word -> word.equals(new StringBuilder(word).reverse().toString())) // Check if palindrome
                .count(); // Count the filtered results

        // Printing the result
        System.out.println("Number of palindromes: " + count);
        
        // Output: Number of palindromes: 3
    }
}

40. Find All Subsets of a List using Stream API Java 8

public class AllSubsets {
    public static void main(String[] args) {
        // Initializing the input list
        List<Integer> list = Arrays.asList(1, 2, 3);

        // List of lists to store all subsets
        List<List<Integer>> subsets = new ArrayList<>();
        
        // Step 1: Add the empty set to the list of subsets
        subsets.add(new ArrayList<>());

        // Step 2: Iterate through each element in the input list
        for (Integer element : list) {
            // Temporary list to store new subsets generated in this iteration
            List<List<Integer>> newSubsets = new ArrayList<>();
            
            // For every existing subset, create a new one by adding the current element
            for (List<Integer> subset : subsets) {
                List<Integer> newSubset = new ArrayList<>(subset);
                newSubset.add(element);
                newSubsets.add(newSubset);
            }
            
            // Add all newly created subsets to the main list
            subsets.addAll(newSubsets);
        }

        // Printing the result
        System.out.println("All Subsets: " + subsets);
        
        // Output for [1, 2, 3]: [[], [1], [2], [1, 2], [3], [1, 3], [2, 3], [1, 2, 3]]
    }
}


41. Reverse a List of Strings using Stream API

public class ReverseListStream {
    public static void main(String[] args) {
        List<String> words = Arrays.asList("apple", "banana", "orange", "grape", "kiwi");

        // Stream API logic to reverse the list
        List<String> reverseWords = words.stream()
                .collect(Collectors.collectingAndThen(Collectors.toList(), list -> {
                    Collections.reverse(list);
                    return list;
                }));

        System.out.println("Reversed (Stream): " + reverseWords);
        // Output: [kiwi, grape, orange, banana, apple]
    }
}

42. Count Number of Characters in a List of Strings using Stream

public class CountCharacters {
    public static void main(String[] args) {
        // Initializing the list of strings
        List<String> words = Arrays.asList("apple", "banana", "orange", "grape");

        // Using Java 8 Stream API to count total characters
        int totalCharacters = words.stream()
                .mapToInt(String::length) // Convert each string to its length (int)
                .sum();                   // Sum all lengths

        // Printing the result
        System.out.println("Total number of characters: " + totalCharacters);
        
        // Output for ["apple", "banana", "orange", "grape"]: 22
    }
}


43. Find the First Non Repeated Character in String using Streams

public class FirstNonRepeatedCharacter {
    public static void main(String[] args) {
        String input = "saurabh"; // Sample input

        // Step 1: Count character occurrences while preserving order using LinkedHashMap
        Map<Character, Integer> characterCount = new LinkedHashMap<>();
        for (char c : input.toCharArray()) {
            characterCount.put(c, characterCount.getOrDefault(c, 0) + 1);
        }

        // Step 2: Use Stream API to find the first character with a count of 1
        characterCount.entrySet().stream()
                .filter(entry -> entry.getValue() == 1) // Keep only non-repeated characters
                .map(Map.Entry::getKey)                 // Extract the character
                .findFirst()                           // Get the first one in the map
                .ifPresent(System.out::println);       // Print the result

        // Output for "saurabh": s
    }
}


or 

public class FirstNonRepeatedCharacter {
    public static void main(String[] args) {
        String input = "saurabh";

        input.chars() // Returns an IntStream of characters
            .mapToObj(c -> (char) c) // Convert int to Character
            .collect(Collectors.groupingBy(
                Function.identity(), 
                LinkedHashMap::new, // Maintains insertion order
                Collectors.counting()
            ))
            .entrySet().stream()
            .filter(entry -> entry.getValue() == 1)
            .map(Map.Entry::getKey)
            .findFirst()
            .ifPresent(System.out::println);
            
        // Output: s
    }
}

44. Count Occurrences of Each Element in a List using Streams API

public class CountOccurrences {
    public static void main(String[] args) {
        // Initializing the list with repeating strings
        List<String> words = Arrays.asList("apple", "banana", "apple", "grape", "banana", "orange", "banana");

        // Approach 1: Resulting in a Map<String, Long>
        Map<String, Long> occurrencesLong = words.stream()
                .collect(Collectors.groupingBy(Function.identity(), Collectors.counting()));

        // Approach 2: Resulting in a Map<String, Integer> using collectingAndThen
        Map<String, Integer> occurrencesInt = words.stream()
                .collect(Collectors.groupingBy(
                        Function.identity(),
                        Collectors.collectingAndThen(Collectors.counting(), Long::intValue)
                ));

        // Printing results
        System.out.println("Occurrences (Long): " + occurrencesLong);
        System.out.println("Occurrences (Integer): " + occurrencesInt);
        
        // Output: {orange=1, banana=3, apple=2, grape=1}
    }
}

45. identifies how many times each character appears while keeping them in order

public class CharGroup {
    public static void main(String[] args) {
        String input = "saurabh";

        Map<Character, Long> counts = input.chars()
            .mapToObj(c -> (char) c)
            .collect(Collectors.groupingBy(
                Function.identity(), 
                LinkedHashMap::new, 
                Collectors.counting()
            ));

        System.out.println(counts);
        // Output: {s=1, a=2, u=1, r=1, b=1, h=1}
    }
}



46. Check If a List Contains a Sub-list using Java 8 Streams API

public class CheckSubList {
    public static void main(String[] args) {
        // Main list and the sub-list to search for
        List<Integer> list = Arrays.asList(1, 2, 3, 4, 5, 6);
        List<Integer> subList = Arrays.asList(3, 4, 5);

        // logic to check if subList exists within list
        boolean containsSubList = IntStream.rangeClosed(0, list.size() - subList.size())
                .anyMatch(i -> list.subList(i, i + subList.size()).equals(subList));

        // Result
        System.out.println("Contains sub-list: " + containsSubList);
        
        // Output for [1,2,3,4,5,6] and [3,4,5]: true
    }
}

47. Find Common Elements Between Two Lists using Java 8 Streams

public class FindCommonElements {
    public static void main(String[] args) {
        // Defining the two lists
        List<String> list1 = Arrays.asList("apple", "banana", "grape", "orange");
        List<String> list2 = Arrays.asList("banana", "grape", "kiwi");

        // Using Stream API to find common elements
        Set<String> commonElements = list1.stream()
                .filter(list2::contains)  // Keep elements that are also present in list2
                .collect(Collectors.toSet()); // Collect result into a Set to ensure uniqueness

        // Printing the result
        System.out.println("Common list elements: " + commonElements);
        
        // Output for the sample input: [banana, grape]
    }
}

48. Find Element Closest to a Given Value from List using Java 8

public class FindClosestValue {
    public static void main(String[] args) {
        // Sample list of numbers
        List<Integer> numbers = Arrays.asList(10, 22, 35, 41);
        int targetValue = 30;

        // Using Stream API to find the closest element
        int closestValue = numbers.stream()
                .min((n1, n2) -> Integer.compare(
                        Math.abs(n1 - targetValue), // Distance of n1 from target
                        Math.abs(n2 - targetValue)  // Distance of n2 from target
                ))
                .orElse(0); // Default value if the list is empty

        // Printing the result
        System.out.println("Closest value to " + targetValue + ": " + closestValue);
        
        // Output for [10, 22, 35, 41] and target 30: 35
    }
}


49. Find First Longest Word in A Sentence using the Java 8 Stream


public class FindFirstLongestWord {
    public static void main(String[] args) {
        String sentence = "my name is saurabh kumar and i work at capgemini as a java developer";

        // Approach 1: Using Arrays.stream and a custom comparator logic
        String longestWord1 = Arrays.stream(sentence.split(" "))
                .max((w1, w2) -> Integer.compare(w1.length(), w2.length()))
                .orElse("");

        // Approach 2: Using Comparator.comparingInt (more concise)
        String longestWord2 = Arrays.stream(sentence.split(" "))
                .max(Comparator.comparingInt(String::length))
                .orElse("");

        System.out.println("Longest Word: " + longestWord2);
        
        // Output for the sample sentence: capgemini
    }
}

50. Count Vowels in a List of Strings using Java 8 Streams API

public class CountVowels {
    public static void main(String[] args) {
        // Sample list of strings
        List<String> words = Arrays.asList("apple", "banana", "grape", "orange");

        // Reference string containing all vowels (case-insensitive)
        String vowels = "AEIOUaeiou";

        // Using Stream API to count total vowels
        long count = words.stream()
                .flatMapToInt(String::chars) // Convert each string to an IntStream of characters
                .filter(c -> vowels.indexOf(c) != -1) // Keep only characters found in the vowels string
                .count(); // Count the occurrences

        // Output the result
        System.out.println("Total Vowels: " + count);
        
        // Output for ["apple", "banana", "grape", "orange"]: 10
    }
}

51.  Find the Shortest String in a List using Java 8 Stream API


public class FindShortestString {
    public static void main(String[] args) {
        // Sample list of strings
        List<String> words = Arrays.asList("apple", "banana", "kiwi", "orange", "grape");

        // Using Stream API to find the shortest string
        Optional<String> shortestString = words.stream()
                .min((s1, s2) -> Integer.compare(s1.length(), s2.length()));

        // Display the result if present
        shortestString.ifPresent(word -> 
            System.out.println("Shortest string in list: " + word)
        );
        
        // Output for ["apple", "banana", "kiwi", "orange", "grape"]: kiwi
    }
}

52. Find First Repeated Element in a List using Java 8 Stream API

public class FindFirstRepeated {
    public static void main(String[] args) {
        // Sample input list with duplicates
        List<Integer> numbers = Arrays.asList(1, 2, 3, 4, 5, 4, 2, 5, 3, 6);

        // A Set to store unique elements as we process the stream
        Set<Integer> seen = new HashSet<>();

        // Logic to find the first repeated element
        int firstRepeated = numbers.stream()
                .filter(n -> !seen.add(n)) // If add(n) returns false, the number is already in the set
                .findFirst()                // Get the very first one that triggers the filter
                .orElse(-1);               // Default value if no repeats are found

        // Result Output
        System.out.println("First repeated element: " + firstRepeated);
        
        // Output for [1, 2, 3, 4, 5, 4, 2, 5, 3, 6]: 4
    }
}

53. Sort Strings by Their Last Character using Java 8 Streams API

public class SortByLastChar {
    public static void main(String[] args) {
        // Sample list of strings
        List<String> words = Arrays.asList("apple", "banana", "grape", "orange", "kiwi");

        // Using Stream API to sort by the last character
        List<String> sortedWords = words.stream()
                .sorted(Comparator.comparingInt(s -> s.charAt(s.length() - 1)))
                .collect(Collectors.toList());

        // Printing the result
        System.out.println("Sorted by last character: " + sortedWords);
        
        // Output: [banana, apple, grape, orange, kiwi]
        // Note: banana ends in 'a' (first). apple, grape, orange end in 'e' (original order maintained).
    }
}


54. Find Difference Between Two Lists using Java 8 Streams API

public class FindListDifference {
    public static void main(String[] args) {
        // Sample input lists
        List<Integer> list1 = Arrays.asList(1, 2, 3, 4, 5);
        List<Integer> list2 = Arrays.asList(3, 4, 5, 6, 7);

        // Finding the difference (elements in list1 but not in list2)
        List<Integer> difference = list1.stream()
                .filter(n -> !list2.contains(n)) // Keep if NOT in list2
                .collect(Collectors.toList());

        // Result output
        System.out.println("Difference value: " + difference);
        
        // Output for [1, 2, 3, 4, 5] and [3, 4, 5, 6, 7]: [1, 2]
    }
}


55. Reverse the Characters of Each String in a List using Java 8

public class ReverseCharacters {
    public static void main(String[] args) {
        // Sample input list
        List<String> words = Arrays.asList("apple", "banana", "cherry");

        // Using Stream API to reverse each string
        List<String> reversedWords = words.stream()
                .map(word -> new StringBuilder(word).reverse().toString())
                .collect(Collectors.toList());

        // Printing the result
        System.out.println("Reverse word: " + reversedWords);
        
        // Output for ["apple", "banana", "cherry"]: [elppa, ananab, yrrehc]
    }
}


56. Find All Unique Characters in String using Java 8 Streams API


public class FindUniqueCharacters {
    public static void main(String[] args) {
        String str = "hello world";

        // Using Stream API to find unique characters
        Set<Character> uniqueChars = str.chars() // Returns an IntStream of character codes
                .mapToObj(c -> (char) c)         // Convert int codes back to Character objects
                .filter(c -> c != ' ')           // Optional: Exclude spaces
                .collect(Collectors.toCollection(LinkedHashSet::new)); // Maintain insertion order

        // Printing the result
        System.out.println("Unique characters: " + uniqueChars);
        
        // Output: [h, e, l, o, w, r, d]
    }
}


56. Find Longest Words in a Sentence Using Java 8 Streams API

public class FindLongestWords {
    public static void main(String[] args) {
        String sentence = "my name is saurabh and i work at capgemini as a java developer";

        // Step 1: Find the maximum length in the sentence
        int maxLength = Arrays.stream(sentence.split(" "))
                .mapToInt(String::length)
                .max()
                .orElse(0);

        // Step 2: Collect all words that have this maximum length
        List<String> longestWords = Arrays.stream(sentence.split(" "))
                .filter(word -> word.length() == maxLength)
                .collect(Collectors.toList());

        // Printing the result
        System.out.println("Longest word(s): " + longestWords);
        
        // Output for the sample sentence: [capgemini, developer]
    }
}


57. Find Longest Palindrome in a List using Java 8 Streams API

public class LongestPalindrome {
    public static void main(String[] args) {
        List<String> words = Arrays.asList("madam", "hello", "civic", "noon", "level", "racecar", "cap");

        // Step 1: Filter the list to find all palindromes
        List<String> palindromes = words.stream()
                .filter(word -> word.equalsIgnoreCase(new StringBuilder(word).reverse().toString()))
                .collect(Collectors.toList());

        if (palindromes.isEmpty()) {
            System.out.println("No palindrome found");
        } else {
            // Step 2: Find the maximum length among the found palindromes
            int maxLength = palindromes.stream()
                    .mapToInt(String::length)
                    .max()
                    .orElse(0);

            // Step 3: Collect all palindromes that match the maximum length
            List<String> longestPalindromes = palindromes.stream()
                    .filter(p -> p.length() == maxLength)
                    .collect(Collectors.toList());

            System.out.println("Longest palindrome: " + longestPalindromes);
        }
        
        // Output for the sample list: [racecar]
    }
}


58. Calculate Factorials of a List of Numbers using Java 8 Stream

public class CalculateFactorial {
    public static void main(String[] args) {
        // Sample input list
        List<Integer> numbers = Arrays.asList(1, 2, 3, 4, 5, 6);

        // Using Stream API to map each number to its factorial
        List<Integer> factorials = numbers.stream()
                .map(CalculateFactorial::factorial) // Method reference to the recursive method
                .collect(Collectors.toList());

        // Printing the result
        System.out.println("Factorials: " + factorials);
        
        // Output: [1, 2, 6, 24, 120, 720]
    }

    // Recursive method to calculate factorial of a number
    private static int factorial(int n) {
        return (n == 0) ? 1 : n * factorial(n - 1);
    }
}

59. Find the Average Length of Strings in List in Java 8 Streams

public class FindAverageLength {
    public static void main(String[] args) {
        // Sample input list
        List<String> words = Arrays.asList("apple", "banana", "kiwi");

        // Using Stream API to find the average string length
        double averageLength = words.stream()
                .mapToInt(String::length) // Convert words to their lengths (IntStream)
                .average()                // Calculate the average
                .orElse(0.0);             // Default to 0.0 if the list is empty

        // Printing the result
        System.out.println("Average string length: " + averageLength);
        
        // Output for ["apple", "banana", "kiwi"]: 5.0
        // apple (5) + banana (6) + kiwi (4) = 15. Total words = 3. 15 / 3 = 5.0
    }
}

60. Find the Most Frequent Element in List using Java 8

public class MostFrequentElement {
    public static void main(String[] args) {
        List<Integer> numbers = Arrays.asList(1, 2, 3, 2, 1, 3);

        // Validation for empty list
        if (numbers.isEmpty()) {
            System.out.println("The list is empty; no frequent element to find.");
            return;
        }

        // Step 1: Create a frequency map {element -> count}
        Map<Integer, Long> frequencyMap = numbers.stream()
                .collect(Collectors.groupingBy(Function.identity(), Collectors.counting()));

        // Step 2: Find the maximum frequency value
        long maxFrequency = frequencyMap.values().stream()
                .max(Long::compare)
                .orElse(0L);

        // Step 3: Collect all elements that have the maximum frequency
        List<Integer> mostFrequent = frequencyMap.entrySet().stream()
                .filter(entry -> entry.getValue() == maxFrequency)
                .map(Map.Entry::getKey)
                .collect(Collectors.toList());

        System.out.println("Most frequent element(s): " + mostFrequent);
        
        // Output for [1, 2, 3, 2, 1, 3]: [1, 2, 3] (since all appear twice)
    }
}

61. Count the Number of Digits in a String in Java 8 Streams API

public class CountStringDigits {
    public static void main(String[] args) {
        String str = "hello 123";

        // Using Stream API to count digits
        long digitCount = str.chars()            // Returns an IntStream of character codes
                .filter(Character::isDigit)      // Filters for characters that are digits
                .count();                        // Returns the total count

        // Printing the result
        System.out.println("Digit count: " + digitCount);
        
        // Output for "hello 123": 3
    }
}

62.Create a Map from Two Lists using Java 8 Stream API

public class CreateMapFromTwoLists {
    public static void main(String[] args) {
        // List 1: Keys
        List<String> keys = Arrays.asList("a", "b", "c");
        
        // List 2: Values
        List<Integer> values = Arrays.asList(1, 2, 3);

        // Creating a map using Stream API
        Map<String, Integer> map = keys.stream()
                .collect(Collectors.toMap(
                        key -> key,                                // Key mapper
                        key -> values.get(keys.indexOf(key))        // Value mapper using index
                ));

        // Printing the result
        System.out.println("Created map: " + map);
        
        // Output: {a=1, b=2, c=3}
    }
}

63. Group strings by their length using the Java 8 Streams API


public class GroupByLength {
    public static void main(String[] args) {
        // Sample input list
        List<String> words = Arrays.asList("apple", "bat", "cat", "banana", "crab");

        // Using Stream API to group strings by length
        Map<Integer, List<String>> groupedByLength = words.stream()
                .collect(Collectors.groupingBy(String::length)); // Grouping by string length

        // Printing the result using forEach
        groupedByLength.forEach((length, group) -> {
            System.out.println(length + ": " + group);
        });

        /*
        Expected Output:
        3: [bat, cat]
        5: [apple, crab]
        6: [banana]
        */
    }
}

64. Find Numbers Starting with 1 in Java 8 Stream API


public class NumbersStartingWithOne {
    public static void main(String[] args) {
        // Sample input list
        List<Integer> numbers = Arrays.asList(10, 15, 8, 49, 25, 98, 32);

        // Using Stream API to find numbers starting with '1'
        numbers.stream()
                .map(s -> s + "")             // Convert each integer to a String
                .filter(s -> s.startsWith("1")) // Filter strings that start with "1"
                .forEach(System.out::println);  // Print each matching result

        // Output for the sample list:
        // 10
        // 15
    }
}

65. Sum and Sort Transactions by Date in Java 8 Streams API

import java.util.*;
import java.util.stream.Collectors;

public class TransactionByDate {
    public static void main(String[] args) {
        // List of transactions (Date, Amount)
        List<TransactionRecord> transactions = Arrays.asList(
            new TransactionRecord("2024-12-23", 100),
            new TransactionRecord("2024-12-24", 200),
            new TransactionRecord("2024-12-25", 300),
            new TransactionRecord("2024-12-24", 400),
            new TransactionRecord("2024-12-25", 500)
        );

        // Step 1: Group by date and sum the amounts
        Map<String, Integer> sumByDate = transactions.stream()
                .collect(Collectors.groupingBy(
                        TransactionRecord::getDate,
                        Collectors.summingInt(TransactionRecord::getAmount)
                ));

        // Step 2: Sort the results by date and print
        System.out.println("Date\t\tAmount");
        sumByDate.entrySet().stream()
                .sorted(Map.Entry.comparingByKey())
                .forEach(entry -> System.out.println(entry.getKey() + "\t" + entry.getValue()));
    }
}

// Custom class for transaction records
class TransactionRecord {
    private String date;
    private int amount;

    public TransactionRecord(String date, int amount) {
        this.date = date;
        this.amount = amount;
    }

    public String getDate() { return date; }
    public int getAmount() { return amount; }
}

66. Find Employees by Department using the Java 8 Streams API


public class FindEmployeeByDepartment {
    public static void main(String[] args) {
        // Step 1: Initialize a list of employees
        List<Employee> employeeList = Arrays.asList(
            new Employee("Saurabh", "IT"),
            new Employee("Shubham", "HR"),
            new Employee("Sony", "IT"),
            new Employee("Rahul", "HR")
        );

        // Step 2: Use Stream API to filter by department (e.g., "IT")
        List<Employee> itEmployees = employeeList.stream()
                .filter(e -> "IT".equals(e.getDepartment())) // Filter by department name
                .collect(Collectors.toList());               // Collect results into a list

        // Step 3: Print the results
        itEmployees.forEach(System.out::println);
        
        /* Output for "IT":
        Employee{name='Saurabh', department='IT'}
        Employee{name='Sony', department='IT'}
        */
    }
}

// Custom Employee class
class Employee {
    private String name;
    private String department;

    public Employee(String name, String department) {
        this.name = name;
        this.department = department;
    }

    public String getDepartment() { return department; }

    @Override
    public String toString() {
        return "Employee{name='" + name + "', department='" + department + "'}";
    }
}


67. Find the Total Salary by Department using Java 8 Stream API

import java.util.*;
import java.util.stream.Collectors;

public class TotalSalaryByDepartment {
    public static void main(String[] args) {
        // Step 1: Initialize a list of employees
        List<Employee> employeeList = Arrays.asList(
            new Employee("Rajesh Kumar", "IT", 60000.0),
            new Employee("Suresh", "IT", 65000.0),
            new Employee("Mahesh", "HR", 55000.0),
            new Employee("Ramesh", "HR", 45000.0),
            new Employee("Ganesh", "Finance", 70000.0)
        );

        // Step 2: Use Stream API to group by department and sum salaries
        Map<String, Double> totalSalaryByDept = employeeList.stream()
                .collect(Collectors.groupingBy(
                        Employee::getDepartment,            // Key: Department Name
                        Collectors.summingDouble(Employee::getSalary) // Value: Sum of Salaries
                ));

        // Step 3: Print the results
        totalSalaryByDept.forEach((dept, salary) -> {
            System.out.println(dept + ": " + salary);
        });

        /*
        Expected Output:
        Finance: 70000.0
        HR: 100000.0
        IT: 125000.0
        */
    }
}

// Custom Employee class
class Employee {
    private String name;
    private String department;
    private double salary;

    public Employee(String name, String department, double salary) {
        this.name = name;
        this.department = department;
        this.salary = salary;
    }

    public String getDepartment() { return department; }
    public double getSalary() { return salary; }
}
68. Find Highest Salary Employee in Java 8 Streams API

import java.util.*;

public class FindHighestSalary {
    public static void main(String[] args) {
        // Step 1: Initialize a list of employees
        List<Employee> employeeList = Arrays.asList(
            new Employee("Rahul Sharma", 50000),
            new Employee("Subham Varma", 82000),
            new Employee("Vikas Gupta", 56000),
            new Employee("Priya Singh", 90000)
        );

        // Step 2: Use Stream API to find the employee with the highest salary
        Employee highestPaid = employeeList.stream()
                .max(Comparator.comparingDouble(Employee::getSalary)) // Compare by salary
                .orElseThrow(() -> new RuntimeException("No employee found")); // Handle empty list

        // Step 3: Print the result
        System.out.println("Highest paid employee: " + highestPaid);
        
        // Output for the sample data: Employee{name='Priya Singh', salary=90000}
    }
}

// Custom Employee class
class Employee {
    private String name;
    private double salary;

    public Employee(String name, double salary) {
        this.name = name;
        this.salary = salary;
    }

    public double getSalary() { return salary; }

    @Override
    public String toString() {
        return "Employee{name='" + name + "', salary=" + salary + "}";
    }
}
69. Find Top 3 Highest Paid Employees in IT Department using Java


public class TopPaidEmployees {
    public static void main(String[] args) {
        // Step 1: Initialize list of employees
        List<Employee> employeeList = Arrays.asList(
            new Employee("Rajesh", "IT", 150000),
            new Employee("Suresh", "HR", 120000),
            new Employee("Mahesh", "IT", 200000),
            new Employee("Gaurav", "IT", 250000),
            new Employee("Amit", "IT", 180000)
        );

        // Step 2: Use Stream API to filter, sort, and limit
        List<Employee> top3IT = employeeList.stream()
                .filter(e -> "IT".equals(e.getDepartmentName())) // Filter by department
                .sorted(Comparator.comparingDouble(Employee::getSalary).reversed()) // Sort descending
                .limit(3)                                        // Take only the top 3
                .collect(Collectors.toList());

        // Step 3: Print results
        top3IT.forEach(System.out::println);
        
        /* Output:
        Employee{name='Gaurav', dept='IT', salary=250000.0}
        Employee{name='Mahesh', dept='IT', salary=200000.0}
        Employee{name='Amit', dept='IT', salary=180000.0}
        */
    }
}

// Custom Employee class
class Employee {
    private String name;
    private String departmentName;
    private double salary;

    public Employee(String name, String departmentName, double salary) {
        this.name = name;
        this.departmentName = departmentName;
        this.salary = salary;
    }

    public String getDepartmentName() { return departmentName; }
    public double getSalary() { return salary; }

    @Override
    public String toString() {
        return "Employee{name='" + name + "', dept='" + departmentName + "', salary=" + salary + "}";
    }
}

70. Java stream employee class  example using group by

Employee class

class Employee {
    private int id;
    private String name;
    private String department;
    private double salary;

    public Employee(int id, String name, String department, double salary) {
        this.id = id;
        this.name = name;
        this.department = department;
        this.salary = salary;
    }

    public int getId() {
        return id;
    }

    public String getName() {
        return name;
    }

    public String getDepartment() {
        return department;
    }

    public double getSalary() {
        return salary;
    }
}
Sample data

List<Employee> employees = Arrays.asList(
        new Employee(1, "Amit", "IT", 60000),
        new Employee(2, "Rohit", "HR", 45000),
        new Employee(3, "Neha", "IT", 70000),
        new Employee(4, "Priya", "Finance", 50000),
        new Employee(5, "Ankit", "HR", 48000)
);

1. Group employees by department

Map<String, List<Employee>> empByDept =
        employees.stream()
                 .collect(Collectors.groupingBy(Employee::getDepartment));

empByDept.forEach((dept, empList) -> {
    System.out.println(dept);
    empList.forEach(e -> System.out.println("  " + e.getName()));
});

2. Count employees in each department

Map<String, Long> countByDept =
        employees.stream()
                 .collect(Collectors.groupingBy(
                         Employee::getDepartment,
                         Collectors.counting()
                 ));

System.out.println(countByDept);

3. Average salary per department

Map<String, Double> avgSalaryByDept =
        employees.stream()
                 .collect(Collectors.groupingBy(
                         Employee::getDepartment,
                         Collectors.averagingDouble(Employee::getSalary)
                 ));

System.out.println(avgSalaryByDept);

4. Highest paid employee in each department

Map<String, Optional<Employee>> highestPaidByDept =
        employees.stream()
                 .collect(Collectors.groupingBy(
                         Employee::getDepartment,
                         Collectors.maxBy(Comparator.comparingDouble(Employee::getSalary))
                 ));

highestPaidByDept.forEach((dept, emp) ->
        System.out.println(dept + " -> " + emp.get().getName())
);

5. Group department → employee names only

Map<String, List<String>> deptToNames =
        employees.stream()
                 .collect(Collectors.groupingBy(
                         Employee::getDepartment,
                         Collectors.mapping(Employee::getName, Collectors.toList())
                 ));

System.out.println(deptToNames);


71. find the longest string in a Java array

import java.util.Arrays;
import java.util.Comparator;
import java.util.Optional;

public class Main {
    public static void main(String[] args) {
        String[] words = {"apple", "banana", "cherry", "huckleberry", "fig"};

        Optional<String> longest = Arrays.stream(words)
                .max(Comparator.comparingInt(String::length));
                
        String longest = Arrays.stream(words)
        .sorted((a, b) -> Integer.compare(b.length(), a.length()))
        .findFirst()
        .orElse("");

        Optional<String> longest = Arrays.stream(words)
        .sorted(Comparator.comparingInt(String::length).reversed()) // Largest to smallest
        .findFirst();

// Output: hippopotamus

        
        longest.ifPresent(s -> System.out.println("Largest string: " + s));
    }
}

72. for minimum length string inside one single method.

import java.util.*;

public class Main {

    public static void main(String[] args) {
        String[] words = {"apple", "banana", "cherry", "huckleberry", "fig"};

        findMinimumWays(words);
    }

    public static void findMinimumWays(String[] words) {

        // 1️⃣ Using min() – Best approach
        Optional<String> min1 = Arrays.stream(words)
                .min(Comparator.comparingInt(String::length));

        min1.ifPresent(s -> System.out.println("Using min(): " + s));


        // 2️⃣ Using sorted() ascending
        String min2 = Arrays.stream(words)
                .sorted(Comparator.comparingInt(String::length))
                .findFirst()
                .orElse("");

        System.out.println("Using sorted(): " + min2);


        // 3️⃣ Using reduce()
        String min3 = Arrays.stream(words)
                .reduce((a, b) -> a.length() <= b.length() ? a : b)
                .orElse("");

        System.out.println("Using reduce(): " + min3);
     
     String smallest = Arrays.stream(words)
    .sorted((a, b) -> Integer.compare(a.length(), b.length()))
    .findFirst()
    .orElse("");

        // 4️⃣ Using simple loop (Interview favorite)
        String min4 = words[0];
        for (int i = 1; i < words.length; i++) {
            if (words[i].length() < min4.length()) {
                min4 = words[i];
            }
        }

        System.out.println("Using loop: " + min4);
    }
}

73. Here are all the getter methods available in the IntSummaryStatistics

import java.util.Arrays;
import java.util.IntSummaryStatistics;

public class Main {
    public static void main(String[] args) {
        int[] numbers = {10, 20, 30, 40, 50};

        // Create the statistics object
        IntSummaryStatistics stats = Arrays.stream(numbers).summaryStatistics();

        // Access all the "get" methods
        System.out.println("Total Count: " + stats.getCount());   // 5
        System.out.println("Total Sum:   " + stats.getSum());     // 150
        System.out.println("Minimum:     " + stats.getMin());     // 10
        System.out.println("Maximum:     " + stats.getMax());     // 50
        System.out.println("Average:     " + stats.getAverage()); // 30.0
        
        // Bonus: String representation of all stats
        System.out.println("\nAll stats at once: " + stats.toString());
    }
}

74. Given a string of words, separate the words into two categories: Palindromes and Non-Palindromes. Within each category, the words should be sorted by their length in ascending order.

Example Input: "hi oo how are your level comes"
{Non-Palindromes=[hi, how, are, your, comes], Palindromes=[oo, level]}
import java.util.*;
import java.util.stream.Collectors;

public class PalindromeSort {
    public static void main(String[] args) {
        String input = "hi oo how are your level comes";

        Map<String, List<String>> result = Arrays.stream(input.split(" "))
            .collect(Collectors.groupingBy(
                // Classifier: Checks if word is a palindrome
                word -> word.equals(new StringBuilder(word).reverse().toString()) 
                        ? "Palindromes" : "Non-Palindromes",
                
                // Downstream collector: Sorts the list by length
                Collectors.collectingAndThen(
                    Collectors.toList(),
                    list -> list.stream()
                        .sorted(Comparator.comparingInt(String::length))
                        .collect(Collectors.toList())
                )
            ));

        System.out.println(result);
    }
}


75. distinct skills per department using Java Stream

import java.util.*;
import java.util.stream.Collectors;

public class Main {
    public static void main(String[] args) {

        List<Employee> employees = Arrays.asList(
                new Employee("A", "IT", "Java"),
                new Employee("B", "IT", "Spring"),
                new Employee("C", "IT", "Java"),
                new Employee("D", "HR", "Communication"),
                new Employee("E", "HR", "Recruitment"),
                new Employee("F", "HR", "Communication")
        );

        Map<String, Set<String>> result =
                employees.stream()
                        .collect(Collectors.groupingBy(
                                Employee::getDepartment,
                                Collectors.mapping(
                                        Employee::getSkill,
                                        Collectors.toSet()
                                )
                        ));

        result.forEach((dept, skills) ->
                System.out.println(dept + " -> " + skills));
    }
}
IT -> [Java, Spring]
HR -> [Communication, Recruitment]

76. 3rd longest string based on stream


import java.util.*;
import java.util.stream.*;

public class Main {
    public static void main(String[] args) {

        List<String> list = Arrays.asList(
                "Java",
                "SpringBoot",
                "Microservices",
                "AWS",
                "ReactJS",
                "Hibernate"
        );

        String thirdLongest = list.stream()
                .sorted((a, b) -> Integer.compare(b.length(), a.length()))
                .skip(2)
                .findFirst()
                .orElse(null);
        String thirdLongest = list.stream()
                .sorted(Comparator.comparing(String::length).reversed())
                .skip(2)
                .findFirst()
                .orElse(null);
        String thirdLongest = list.stream()
                .sorted((a, b) -> b.length() - a.length())  // using minus
                .skip(2)
                .findFirst()
                .orElse(null);
        System.out.println(thirdLongest); // Hibernate
    }
}

77. To find numbers starting with 1 using Java Streams

import java.util.*;
import java.util.stream.*;

public class Main {
    public static void main(String[] args) {
        List<Integer> numbers = Arrays.asList(10, 22, 15, 8, 111, 45, 1);

        List<Integer> result = numbers.stream()
            .map(String::valueOf)           // 1. Convert to String
            .filter(s -> s.startsWith("1"))  // 2. Filter logic
            .map(Integer::valueOf)          // 3. Convert back to Integer
            .collect(Collectors.toList());

       List<Integer> result = myList.stream()
        .map(Object::toString)
        .filter(s -> s.startsWith("1"))
        .map(Integer::valueOf)
        .collect(Collectors.toList());
       System.out.println(result); // Output: [10, 15, 111, 1]
    }
}

78.mapToInt() is used to convert a Stream of objects into an IntStream.

import java.util.*;
import java.util.stream.*;

public class Main {
    public static void main(String[] args) {
        List<String> list = Arrays.asList("10", "20", "30");

        int sum = list.stream()
                .mapToInt(Integer::parseInt)
                .sum();

        System.out.println(sum); // 60
    }
}

79. You want the special character count using Java Stream for the string "JaEfV&a!".

public class Main {
    public static void main(String[] args) {

        String str = "JaEfV&a!";

        long count = str.chars()
                .filter(ch -> !Character.isLetterOrDigit(ch) && !Character.isWhitespace(ch))
                .count();

        System.out.println("Special character count = " + count);
    }
}
80. Sort numbers by frequency (ascending) and return unique numbers in that order.

import java.util.*;
import java.util.function.Function;
import java.util.stream.Collectors;

public class Main {
    public static void main(String[] args) {

        List<Integer> arr = Arrays.asList(1,2,3,3,4,3,3,1,1,2);

        List<Integer> result = arr.stream()
                .collect(Collectors.groupingBy(Function.identity(), Collectors.counting()))
                .entrySet()
                .stream()
                .sorted(Map.Entry.comparingByValue())
                .map(Map.Entry::getKey)
                .collect(Collectors.toList());

        System.out.println(result); //[4, 2, 1, 3]
    }
}
81. you need sorting by key, then TreeMap works directly because TreeMap automatically sorts by key.

public class Main {
    public static void main(String[] args) {

        List<Integer> arr = Arrays.asList(1,2,3,3,4,3,3,1,1,2);

        Map<Integer, Long> map = arr.stream()
                .collect(Collectors.groupingBy(
                        Function.identity(),
                        TreeMap::new,
                        Collectors.counting()
                ));

        System.out.println(map); //{1=3, 2=2, 3=4, 4=1}
    }
}
82. 
Sort employees by salary in descending order
If two employees have the same salary, then sort them by name in ascending order (case-insensitive)
Return the sorted list using Java Streams

public class Interview {
    public static void main(String[] args) {

        List<Employee> employees = Arrays.asList(
                new Employee("Amit", 90000),
                new Employee("Neha", 90000),
                new Employee("Ravi", 120000),
                new Employee("Pooja", 120000),
                new Employee("Kiran", 85000)
        );

        List<Employee> sortedList = employees.stream()
                .sorted(Comparator
                        .comparingDouble(Employee::getSalary)
                        .reversed()
                        .thenComparing(e -> e.getName().toLowerCase())
                )
                .collect(Collectors.toList());

        sortedList.forEach(System.out::println);
    }
}
83. 
Extract all skills from all employees
Remove duplicate skills
Sort the skills in ascending order
Return the result as a List<String> using Java Streams

public class Interview {
    public static void main(String[] args) {

        List<Employee> employees = Arrays.asList(
                new Employee(1, "Amit", Arrays.asList("Java", "Spring", "Docker")),
                new Employee(2, "Neha", Arrays.asList("Java", "Kafka")),
                new Employee(3, "Ravi", Arrays.asList("AWS", "Docker", "Spring"))
        );

        List<String> allSkills = employees.stream()
                .flatMap(e -> e.getSkills().stream()) // flatten
                .distinct()                           // remove duplicates
                .sorted()                             // sort ascending
                .collect(Collectors.toList());

        System.out.println(allSkills);
    }
}
84.   
Convert the list into a Map<Integer, Employee>
Use id as the key
If duplicate IDs exist, keep the employee with the higher salary
Print the final map

public class Interview {
    public static void main(String[] args) {

        List<Employee> employees = Arrays.asList(
                new Employee(1, "Amit", "IT", 90000),
                new Employee(2, "Ravi", "HR", 120000),
                new Employee(1, "Neha", "IT", 110000), // duplicate id
                new Employee(3, "Pooja", "Finance", 80000),
                new Employee(2, "Kiran", "HR", 95000)  // duplicate id
        );

        Map<Integer, Employee> empMap = employees.stream()
                .collect(Collectors.toMap(
                        Employee::getId,   // key mapper
                        e -> e,            // value mapper
                        (e1, e2) -> e1.getSalary() >= e2.getSalary() ? e1 : e2
                ));

        empMap.forEach((id, emp) ->
                System.out.println(id + " -> " + emp));
    }
}

85. You have a list of `Employee` objects (name, salary, designation). Using Java 8, get the "second highest salary"
```java
Optional<Employee> employee = employees.stream()
        .sorted(Comparator.comparing(Employee::getSalary).reversed())
        .skip(1)
        .findFirst();

employee.ifPresent(System.out::println);
```
or 

List<Employee> employees = Arrays.asList(
                new Employee("A", 50000, "Dev"),
                new Employee("B", 80000, "Lead"),
                new Employee("C", 70000, "QA"),
                new Employee("D", 80000, "Manager"),
                new Employee("E", 60000, "Dev")
        );

        Optional<Double> secondHighestSalary = employees.stream()
                .map(Employee::getSalary)
                .distinct()
                .sorted(Comparator.reverseOrder())
                .skip(1)
                .findFirst();

        secondHighestSalary.ifPresent(System.out::println);

86.
Your stream has a few issues:
Intstream should be IntStream
Arrays need to be converted using Arrays.stream()
To remove negative values, use e >= 0
sum() should be called after the stream pipeline


import java.util.Arrays;
import java.util.stream.IntStream;

public class Main {
    public static void main(String[] args) {

        Integer[] obj1 = {-5, 11, 4, 0, 8};
        Integer[] obj2 = {5, 11, 1, 0, 2};
        Integer[] obj3 = {3, 1, -8, 7};

        int sum = IntStream.concat(
                        IntStream.concat(
                                Arrays.stream(obj1).mapToInt(Integer::intValue),
                                Arrays.stream(obj2).mapToInt(Integer::intValue)
                        ),
                        Arrays.stream(obj3).mapToInt(Integer::intValue)
                )
                .filter(e -> e >= 0)   // remove negatives
                .distinct()            // remove duplicates
                .sum();

        System.out.println(sum);
    }
}

or 

import java.util.Arrays;
import java.util.stream.IntStream;

public class Main {
    public static void main(String[] args) {

        int[] obj1 = {-5, 11, 4, 0, 8};
        int[] obj2 = {5, 11, 1, 0, 2};
        int[] obj3 = {3, 1, -8, 7};

        int sum = IntStream.concat(
                        IntStream.concat(
                                Arrays.stream(obj1),
                                Arrays.stream(obj2)
                        ),
                        Arrays.stream(obj3)
                )
                .filter(n -> n >= 0) // remove negative values
                .distinct()          // remove duplicates
                .sum();

        System.out.println(sum); // 41
    }
}

87.

List<String> names = List.of("Alice", "Bob", "Charlie");

Stream<String> stream = names.stream();

long count = stream.count();

System.out.println("Count: " + count);

stream.forEach(System.out::println);

Output:

Count: 3
Exception in thread "main" java.lang.IllegalStateException:
stream has already been operated upon or closed

88. Sort the list of strings on the basis of last character in Java Stream


public class Main {
    public static void main(String[] args) {
        List<String> list = Arrays.asList("apple", "banana", "kiwi", "mango", "grape");

        List<String> sorted = list.stream()
                .sorted(Comparator.comparing(s -> s.charAt(s.length() - 1)))
                .collect(Collectors.toList());

        System.out.println(sorted);
    }
}
or

public class Main {

    public static void main(String[] args) {

        List<String> words = Arrays.asList(
                "apple",
                "banana",
                "kiwi",
                "mango",
                "grape"
        );

        List<String> sortedWords = words.stream()
                .sorted((s1, s2) -> Character.compare(
                        s1.charAt(s1.length() - 1),
                        s2.charAt(s2.length() - 1)))
                .collect(Collectors.toList());

        System.out.println(sortedWords);
    }
}
89. Altimatrix interview 

import java.util.Map;
import java.util.HashMap;
import java.util.List;
import java.util.stream.Collectors;

public class OrderService {

    private final Map<String, Order> orders = new HashMap<>();

    /**
     * Method 1: Adds a new order to the system.
     * Uses the Order's explicit ID as the key to support reliable lookups.
     */
    public void addOrder(Order order) {
        if (order != null && order.getOrderId() != null) {
            orders.put(order.getOrderId(), order);
        }
    }

    /**
     * Method 2: Filters and retrieves all orders matching a specific status.
     * Time Complexity: O(N)
     */
    public List<Order> getOrdersByStatus(OrderStatus status) {
        return orders.values().stream()
                .filter(order -> order.getStatus() == status)
                .collect(Collectors.toList());
    }

    /**
     * Method 3: Calculates the average delivery time of all stored orders.
     * Prevents NaN results by defaulting to 0.0 if empty.
     * Time Complexity: O(N)
     */
    public double getAverageDeliveryTime() {
        return orders.values().stream()
                .mapToDouble(Order::getDeliveryTimeInMinutes)
                .average()
                .orElse(0.0);
    }

    /**
     * Method 4: Aggregates order counts by customer and returns the top customer names.
     * Time Complexity: O(N + K log K) where K is unique customers.
     */
    public List<String> getTopCustomers(int limit) {
        return orders.values().stream()
                .collect(Collectors.groupingBy(Order::getCustomerName, Collectors.counting()))
                .entrySet().stream()
                .sorted((entry1, entry2) -> Long.compare(entry2.getValue(), entry1.getValue())) // Descending order
                .limit(limit)
                .map(Map.Entry::getKey)
                .collect(Collectors.toList());
    }
}

90. Remove all non-numeric characters and return digits in ascending order
import java.util.stream.Collectors;

public class Main {
    public static void main(String[] args) {
        String str = "123rdf636i7";

        String result = str.chars()
                .filter(Character::isDigit)
                .mapToObj(c -> String.valueOf((char) c))
                .sorted()
                .collect(Collectors.joining());

        System.out.println(result);
    }
}

91. Reverse only extracted numbers

import java.util.Comparator;
import java.util.stream.Collectors;

public class Main {
    public static void main(String[] args) {
        String str = "123rdf636i7";

        String result = str.chars()
                .filter(Character::isDigit)
                .mapToObj(c -> String.valueOf((char) c))
                .sorted(Comparator.reverseOrder())
                .collect(Collectors.joining());

        System.out.println(result);
    }
}

92. LTM interview questions 
import java.time.LocalDate;
import java.util.*;

class StockCollection {
    String date;
    int price;

    public StockCollection(String date, int price) {
        this.date = date;
        this.price = price;
    }
}

class Result {
    int profit;
    String buyDate;
    String sellDate;

    Result(int profit, String buyDate, String sellDate) {
        this.profit = profit;
        this.buyDate = buyDate;
        this.sellDate = sellDate;
    }

    @Override
    public String toString() {
        return "[" + profit + ", \"" + buyDate + "\", \"" + sellDate + "\"]";
    }
}

public class Main {

    static Result getMaxProfit(List<StockCollection> stocks) {
        //ASC
        stocks.sort(
            Comparator.comparing(
                s -> LocalDate.parse(s.date)
            )
        );
        //DESC
        stocks.sort(
              Comparator.comparing(
              (StockCollection s) -> LocalDate.parse(s.date)).reversed()
        );
        //ASC
        stocks.sort((a, b) -> a.date.compareTo(b.date));
        //DESC
        stocks.sort((a, b) -> b.date.compareTo(a.date));
        
        int maxProfit = Integer.MIN_VALUE;
        String buy = "";
        String sell = "";

        for (int i = 1; i < stocks.size(); i++) {

            int profit =
                stocks.get(i).price -
                stocks.get(i - 1).price;

            if (profit > maxProfit) {
                maxProfit = profit;
                buy = stocks.get(i - 1).date;
                sell = stocks.get(i).date;
            }
        }

        return new Result(maxProfit, buy, sell);
    }

    public static void main(String[] args) {

        List<StockCollection> stocks = Arrays.asList(
            new StockCollection("2026-06-01", 2),
            new StockCollection("2026-06-02", 22),
            new StockCollection("2026-06-03", 29),
            new StockCollection("2026-06-04", 21)
        );

        System.out.println(getMaxProfit(stocks));
    }
}


93. INTEGER Use distinct() in Stream:

Integer[] obj3 = {3, 1, -8, 7, 7, 1, 3};

List<Integer> result = Arrays.stream(obj3)
        .distinct()
        .toList();
Integer[] result = Arrays.stream(obj3)
        .distinct()
        .toArray(Integer[]::new);
System.out.println(result);


94. Altassian

import java.util.*;
import java.util.stream.Collectors;

public class EmployeeStreamDemo {

    // Employee class-টি এখন main ক্লাসের ভেতরেই আছে
    public static class Employee {
        private final int id; // Unique key
        private String name;
        private String department;
        private double salary;

        public Employee(int id, String name, String department, double salary) {
            this.id = id;
            this.name = name;
            this.department = department;
            this.salary = salary;
        }

        public int getId() { return id; }
        public String getName() { return name; }
        public String getDepartment() { return department; }
        public double getSalary() { return salary; }

        @Override
        public boolean equals(Object o) {
            if (this == o) return true;
            if (o == null || getClass() != o.getClass()) return false;
            Employee employee = (Employee) o;
            return id == employee.id;
        }

        @Override
        public int hashCode() {
            return Objects.hash(id);
        }

        @Override
        public String toString() {
            return String.format("Employee{id=%d, name='%s', dept='%s', salary=%.2f}", id, name, department, salary);
        }
    }

    public static void main(String[] args) {
        // Sample employee list (এখানে id '1' ডাবল দেওয়া আছে uniqueness চেক করার জন্য)
        List<Employee> employees = Arrays.asList(
            new Employee(1, "Alice", "IT", 75000),
            new Employee(2, "Bob", "HR", 55000),
            new Employee(3, "Charlie", "IT", 90000),
            new Employee(4, "Diana", "Finance", 65000),
            new Employee(1, "Alice Duplicate", "IT", 75000) 
        );

        System.out.println("--- 1. Highest Paid Employee ---");
        Employee highestPaid = employees.stream()
            .distinct() // Unique key (id) দিয়ে ডুপ্লিকেট বাদ দিচ্ছে
            .max(Comparator.comparingDouble(Employee::getSalary))
            .orElse(null);
        System.out.println(highestPaid);

        System.out.println("\n--- 2. Average Salary by Department ---");
        Map<String, Double> avgSalaryByDept = employees.stream()
            .distinct()
            .collect(Collectors.groupingBy(
                Employee::getDepartment,
                Collectors.averagingDouble(Employee::getSalary)
            ));
        avgSalaryByDept.forEach((dept, avg) -> 
            System.out.println(dept + ": ₹" + String.format("%.2f", avg))
        );

        System.out.println("\n--- 3. Earners > ₹60,000 (Sorted Descending) ---");
        List<Employee> highEarnersSorted = employees.stream()
            .distinct()
            .filter(e -> e.getSalary() > 60000)
            .sorted(Comparator.comparingDouble(Employee::getSalary).reversed())
            .collect(Collectors.toList());
        
        highEarnersSorted.forEach(System.out::println);
    }
}


95. Interview PWC


import java.util.concurrent.ExecutorService;
import java.util.concurrent.Executors;

class RoomBooking {

    private boolean booked = false;

    public synchronized void bookRoom(int userId) {

        if (!booked) {
            booked = true;

            System.out.println(
                "User " + userId + " successfully booked Room 1"
            );

        } else {
            System.out.println(
                "User " + userId + " failed. Room already booked"
            );
        }
    }
}

public class Main {

    public static void main(String[] args) {

        RoomBooking room = new RoomBooking();

        ExecutorService executor =
                Executors.newFixedThreadPool(20);

        for (int i = 1; i <= 20; i++) {

            final int userId = i;

            executor.submit(() -> room.bookRoom(userId));
        }

        executor.shutdown();
    }
}
95. Why use volatile then
One thread might update booked = true, but another thread might still read an outdated value because of CPU caching or compiler optimizations.

This is called a visibility problem.

class RoomBooking {

    private volatile boolean booked = false;

    public void bookRoom(int userId) {

        if (!booked) {
            booked = true;
            System.out.println("User " + userId + " booked Room 1");
        } else {
            System.out.println("Room already booked");
        }
    }
}
96. pwc interview 
import java.util.*;
import java.util.stream.*;

public class Main {
    public static void main(String[] args) {

        Map<Integer, Integer> map = new HashMap<>();

        map.put(1, 11);
        map.put(2, 20);
        map.put(3, 15);
        map.put(4, 25);
        map.put(5, 30);

        map.entrySet()
           .stream()
           .filter(e -> e.getValue() % 2 != 0)
           .sorted((a, b) -> b.getKey() - a.getKey())
           .forEach(e ->
               System.out.println(
                   "Key: " + e.getKey() +
                   " Value: " + e.getValue()
               )
           );
    }
}

## 97. Toggle Light Bulbs

**Problem:** Given a list of bulbs, return the bulbs that appear an odd number of times, sorted in descending order.

**Java Solution:**

```java
import java.util.*;
import java.util.stream.*;

class Solution {
    public List<Integer> toggleLightBulbs(List<Integer> bulbs) {
        return bulbs.stream()
                .collect(Collectors.groupingBy(
                        bulb -> bulb,
                        Collectors.counting()
                ))
                .entrySet().stream()
                .filter(entry -> entry.getValue() % 2 != 0)
                .map(Map.Entry::getKey)
                .sorted(Comparator.reverseOrder()) // Descending sort
                .collect(Collectors.toList());
    }
}
```
# 98. LeetCode 3894 - Traffic Signal Color

## Java Stream Solution

```java
import java.util.stream.IntStream;

class Solution {
    public String trafficSignal(int timer) {

        return IntStream.of(timer)
                .mapToObj(t -> {
                    if (t == 0) return "Green";
                    if (t == 30) return "Orange";
                    if (t > 30 && t <= 90) return "Red";
                    return "Invalid";
                })
                .findFirst()
                .get();
    }
}
```

## How It Works

1. `IntStream.of(timer)` creates a stream containing one integer.
2. `mapToObj()` converts the integer into a String.
3. `findFirst()` retrieves the first element.
4. `get()` returns the String result.


# 99. Group Anagrams Using Java 8 Stream API

## Java Code

```java
import java.util.*;
import java.util.stream.*;

public class Main {
    public static void main(String[] args) {

        List<String> words = Arrays.asList(
            "cat", "tea", "tan", "ate", "nat", "bat"
        );

        Map<String, List<String>> groups = words.stream()
            .collect(Collectors.groupingBy(word -> {
                char[] chars = word.toCharArray();
                Arrays.sort(chars);
                return new String(chars);
            }));

        System.out.println(groups.values());
    }
}
```

## Output

```text
[[bat], [cat], [tea, ate], [tan, nat]]
```

# 100. Find Center of Star Graph

## Java Code

import java.util.*;
import java.util.stream.*;

class Solution {
    public int findCenter(int[][] edges) {

        Map<Integer, Long> degree = Arrays.stream(edges)
                .flatMapToInt(edge -> IntStream.of(edge))
                .boxed()
                .collect(Collectors.groupingBy(
                        node -> node,
                        Collectors.counting()
                ));

        return degree.entrySet().stream()
                .filter(entry -> entry.getValue() == edges.length)
                .map(Map.Entry::getKey)
                .findFirst()
                .orElse(-1);
    }
}

## Input
edges = [[1,2],[2,3],[4,2]]

## Output
2
