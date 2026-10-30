```C#
namespace Example3
{
    internal class Program
    {
        static void Main(string[] args)
        {
            // Contains
            string sub = "car";
            string str = "One car";
            bool check = str.Contains(sub); // return true
            Console.WriteLine($"Is {sub} inside {str}? - {check}");

            // IndexOf
            string str2 = "Hello";
            int pos = str2.IndexOf('o'); // return 4
            Console.WriteLine($"The letter 'o' is at position {pos} of {str2}");

            // CompareTo
            string str3 = "Jane";
            string str4 = "Mary";
            int checkComparison = str3.CompareTo(str4); // return -ve number
            Console.WriteLine($"Is {str3} before {str4}? {checkComparison}");
            Console.WriteLine($"-ve: {str3} precedes {str4}");
            Console.WriteLine($"0: {str3} == {str4}");
            Console.WriteLine($"+ve: {str3} falls behind {str4}");

            // Trim
            string str5 = "   James  ";
            string str6 = "H e llo   ";
            string str7 = "xxxxHello worldxxx";
            string str5Trimmed = str5.Trim();
            string str6Trimmed = str6.Trim();
            string str7Trimmed = str7.Trim('x');

            Console.WriteLine($"{str5} trimmed: {str5Trimmed}");
            Console.WriteLine($"{str6} trimmed: {str6Trimmed}");
            Console.WriteLine($"{str7} trimmed: {str7Trimmed}");

        }
    }
}
 
```