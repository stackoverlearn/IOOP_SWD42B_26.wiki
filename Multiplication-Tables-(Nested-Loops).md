```C#
namespace Example2
{
    internal class Program
    {
        static void Main(string[] args)
        {
            /**
             * Application that calculates the x2, x3, x4, x5 mult. tables
             * Expected output:
             * 1 x 2 = 2
             * 2 x 2 = 4
             * .
             * .
             * 10 x 2 = 20
             * 
             */

            // loop the multiplier (tables from 2 => 5)
            int multiplier = 10;
            for (int i = 2; i <= multiplier; i++)
            {
                Console.WriteLine($"Multiplication Table for {i}");
                // loop from 1 to 10
                for (int j = 1; j <= 10; j++)
                {
                    int result = i * j;
                    Console.WriteLine($"{i} x {j} = {result}");
                }
                Console.WriteLine();
            } 
        }
    }
}
 ```