```C#
namespace Example2
{
    internal class Program
    {
        static void Main(string[] args)
        {
            string name = "Tommy";
            Console.WriteLine($"First char: {name[0]}");
            Console.WriteLine($"Last char: {name[name.Length - 1]}");

            string firstName = "James";
            string lastName = "Attard";
            Console.WriteLine($"Full name is: {firstName + " " + lastName}");
        }
    }
}
 
```