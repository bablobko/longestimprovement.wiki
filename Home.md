Welcome to the longestimprovement wiki!
Longest improvement
A student's performance in lab activities should always improve, but that is not always the case.
Since progress is one of the most important metrics for a student, let’s write a program that computes the longest period of increasing performance for any given student.
For example, if his grades for all lab activities in a course are: 9, 7, 8, 2, 5, 5, 8, 7 then the longest period would be 4 consecutive labs (2, 5, 5, 8).
Given an array with the lab grades of a student
Your task is to
write a function that computes and prints to standard output (stdout) the longest period of increasing performance for the student that has these grades
Note that your function will receive the following arguments:
grades
which is an array containing the grades of the student
Data constraints
the length of the array given as input will not exceed 1000 elements

Solution 


      class MyClass {
           public static void longest_improvement(Integer[] grades) {
                            int longest = 0;
                            int current = 0;
                              for (int i = 1; i < grades.length; i++) {
                                   current = (grades[i] < grades[i - 1])?0:current + 1;
                                   longest = (longest < current)?current:longest;
                               }
                                    System.out.println(longest+1);
                     }
                }