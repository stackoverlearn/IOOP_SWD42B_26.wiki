```C#
namespace Example7
{
    internal class Program
    {
        static void Main(string[] args)
        {
            /**
             * 
             * Assess the grade of a student using if..else statements
             * 
             * A: 90 - 100
             * B: 75 - 89
             * C: 60 - 74
             * D: 50 - 59
             * F otherwise
             * 
             */

            char grade; // A,B,C,D,F
            int mark;

            Console.Write("Please enter mark: ");
            mark = int.Parse(Console.ReadLine()); // User input stored as an integer

            if (mark >= 90 && mark <= 100)
            {
                grade = 'A';
            }
            else if (mark >= 75 && mark <= 89)
            {
                grade = 'B';
            }
            else if (mark >= 60 && mark <= 74)
            {
                grade = 'C';
            }
            else if (mark >= 50 && mark <= 59)
            {
                grade = 'D';
            }
            else
            {
                grade = 'F';
            }

            Console.WriteLine($"You mark of {mark} equates to an Attard grade of {grade}");
        }
    }
}
```