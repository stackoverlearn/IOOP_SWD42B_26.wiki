```C#
namespace Example1
{
    internal class Program
    {
        static void Main(string[] args)
        {
            // Create an array of four elements, and add values later

            // VERSION 1 DECLARING ARRAYS
            string[] cars1 = new string[4];
            cars1[0] = "Volvo";
            cars1[1] = "BMW";
            cars1[2] = "Ford";
            cars1[3] = "Mazda";

            // VERSION 2 DECLARING ARRAYS
            string[] cars2 = new string[4] { "Volvo", "BMW", "Ford", "Mazda" };

            // VERSION 3 DECLARING ARRAYS
            string[] cars3 = new string[] { "Volvo", "BMW", "Ford", "Mazda" };

            // VERSION 4 DECLARING ARRAYS
            string[] cars4 = { "Volvo", "BMW", "Ford", "Mazda" };


            // Using for loop to iterate inside an array
            Console.WriteLine("List of cars inside array");
            for (int i = 0; i < cars1.Length; i++)
            {
                Console.WriteLine($"Car brand {i + 1}: {cars1[i]}");
            }

            // Use the same for loop but reverse iterate the array
            // I want to start the loop from i = 3 to i = 0, and everything in between
            Console.WriteLine("List of cars inside array (reverse)");
            for (int i = cars1.Length - 1; i >= 0; i--)
            {
                Console.WriteLine($"Car brand {i + 1}: {cars1[i]}");
            }

            // Using foreach to iterate inside an array
            Console.WriteLine($"List of cars inside array using foreach");
            int carNumber = 1;
            foreach (string car in cars1)
            {
                Console.WriteLine($"Car brand {carNumber}: {car}");
                carNumber++;
            }
        }
    }
}
 
```