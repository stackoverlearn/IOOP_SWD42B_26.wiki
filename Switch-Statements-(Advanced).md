```C#
namespace Example6
{
    internal class Program
    {
        static void Main(string[] args)
        {
            /**
             * 
             * Assess the grade of a student using if..else statements
             * 
             * A: >= 90
             * B: >= 80
             * C: >= 60
             * D: >= 50
             * F otherwise
             * 
             */

            char grade; // A,B,C,D,F
            int mark;

            Console.Write("Please enter mark: ");
            mark = int.Parse(Console.ReadLine()); // User input stored as an integer


            switch (mark)
            {
                case >= 90:
                    grade = 'A';
                    break;
                case >= 80:
                    grade = 'B';
                    break;
                case >= 60:
                    grade = 'C';
                    break;
                case >= 50:
                    grade = 'D';
                    break;
                default:
                    grade = 'F';
                    break;
            }

            Console.WriteLine($"You mark of {mark} equates to an Attard grade of {grade}");
        }
    }
}

```