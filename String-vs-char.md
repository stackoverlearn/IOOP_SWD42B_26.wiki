```C#
namespace Example1
{
    internal class Program
    {
        static void Main(string[] args)
        {
            char[] charArray = { 'J', 'a', 'm', 'e', 's' };
            string stringName = "James";

            Console.Write("Original char[]: ");
            foreach (char c in charArray)
            {
                Console.Write(c);
            }
            Console.WriteLine();

            // Replace the third element to 's'
            charArray[3] = 's';

            Console.Write("Manipulated char[]: ");
            foreach (char c in charArray)
            {
                Console.Write(c);
            }
            Console.WriteLine();

            // String are immutable and the following statement
            // is not going to work!!! You cannot modify string 
            // elements as it is not an array.

            // stringName[3] = "a";
        }
    }
}
 
```