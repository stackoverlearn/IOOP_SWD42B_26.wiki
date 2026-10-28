```C#
using System.Runtime.InteropServices.Marshalling;

namespace Example2
{
    internal class Program
    {
        static void Main(string[] args)
        {
            // Using Generic Lists List<T>
            List<string> studentsList = new List<string>();
            // Length of a list: studentsList.Count

            studentsList.Add("Paul");
            studentsList.Add("xxxxxx");
            studentsList.Add("Jane");
            studentsList.Add("xxxxxx");
            studentsList.Add("John");
            studentsList.Add("xxxxxx");

            Console.WriteLine($"First element in list: {studentsList[0]}");
            Console.WriteLine($"Second element in list: {studentsList[1]}");
            Console.WriteLine($"Length of studentsList: {studentsList.Count}");

            Console.WriteLine();
            Console.WriteLine("Loop through the entire Generic List:");
            for (int i = 0; i < studentsList.Count; i++)
            {
                Console.WriteLine($"Student {i + 1}: {studentsList[i]}");
            }

            Console.WriteLine();
            Console.WriteLine("Loop using a foreach:");
            foreach (string student in studentsList)
            {

                Console.WriteLine($"{student}");
            }

            // Remove firt occurance of "xxxxxx"
            studentsList.Remove("xxxxxx");

            Console.WriteLine();
            Console.WriteLine("Removing first occurance xxxxxx...");
            for (int i = 0; i < studentsList.Count; i++)
            {
                Console.WriteLine($"Student {i + 1}: {studentsList[i]}");
            }

            Console.WriteLine();

            Console.WriteLine("Remove all occurances of xxxxxx");
            for (int i = 0; i < studentsList.Count; i++)
            {
                // Check whether current element is "xxxxxx"
                if (studentsList[i] == "xxxxxx")
                {
                    studentsList.RemoveAt(i); // remove the current element
                    Console.WriteLine($"Element {i} was removed");
                }
            }

            // Output final list (hopefully no 'xxxxxx'
            Console.WriteLine();
            Console.WriteLine("Final List clean from all 'xxxxxx'");
            for (int i = 0; i < studentsList.Count; i++)
            {
                Console.WriteLine($"Student {i + 1}: {studentsList[i]}");
            }

            // compare to:
            // string[] studentsArray = new string[5];
            // studentsArray.Length
            // studentsArray[0] = "Paul"
            // studentsArrya[1] = "Jane"

        }
    }
}
 
```