using System;

namespace Lab20_Variant2
{
    // Власний виняток: коефіцієнт a дорівнює нулю
    class InvalidCoefficientException : ArgumentException
    {
        public double A { get; }
        public double B { get; }

        public InvalidCoefficientException(string message, double a, double b) : base(message)
        {
            A = a;
            B = b;
        }
    }

    // Власний виняток: рівняння не має розв'язків
    class NoSolutionException : Exception
    {
        public double A { get; }
        public double B { get; }

        public NoSolutionException(string message, double a, double b) : base(message)
        {
            A = a;
            B = b;
        }
    }

    class Program
    {
        // Функція для обчислення кореня лінійного рівняння ax + b = 0
        static double SolveLinearEquation(double a, double b)
        {
            // Перевірка: чи є рівняння лінійним
            if (a == 0)
            {
                if (b == 0)
                {
                    throw new NoSolutionException(
                        $"Рівняння 0·x + {b} = 0 має безліч розв'язків (a = 0, b = 0).",
                        a, b);
                }
                else
                {
                    throw new InvalidCoefficientException(
                        $"Рівняння {a}·x + {b} = 0 не є лінійним (a = 0). Розв'язків немає.",
                        a, b);
                }
            }

            // Обчислення кореня
            double x = -b / a;
            return x;
        }

        static void Main(string[] args)
        {
            Console.WriteLine("=== Розв'язування лінійного рівняння ax + b = 0 (Варіант 2) ===\n");

            bool continueProgram = true;

            while (continueProgram)
            {
                try
                {
                    // Введення коефіцієнта a
                    Console.Write("Введіть коефіцієнт a: ");
                    double a = Convert.ToDouble(Console.ReadLine());

                    // Введення коефіцієнта b
                    Console.Write("Введіть коефіцієнт b: ");
                    double b = Convert.ToDouble(Console.ReadLine());

                    // Виклик функції для обчислення кореня
                    double root = SolveLinearEquation(a, b);

                    // Виведення результату
                    Console.WriteLine($"\nРівняння: {a}·x + {b} = 0");
                    Console.WriteLine($"Корінь рівняння: x = {root:F4}");
                }
                catch (InvalidCoefficientException ex)
                {
                    // Обробка випадку, коли a = 0 (рівняння не лінійне)
                    Console.ForegroundColor = ConsoleColor.Red;
                    Console.WriteLine($"\nПОМИЛКА (Некоректний коефіцієнт): {ex.Message}");
                    Console.WriteLine($"a = {ex.A}, b = {ex.B}");
                    Console.ResetColor();
                }
                catch (NoSolutionException ex)
                {
                    // Обробка випадку, коли a = 0 та b = 0 (безліч розв'язків)
                    Console.ForegroundColor = ConsoleColor.Yellow;
                    Console.WriteLine($"\nУВАГА: {ex.Message}");
                    Console.WriteLine($"a = {ex.A}, b = {ex.B}");
                    Console.ResetColor();
                }
                catch (FormatException)
                {
                    // Обробка помилки введення (не число)
                    Console.ForegroundColor = ConsoleColor.Red;
                    Console.WriteLine("\nПОМИЛКА: Введіть коректне число (використовуйте крапку як роздільник).");
                    Console.ResetColor();
                }
                catch (OverflowException)
                {
                    // Обробка переповнення
                    Console.ForegroundColor = ConsoleColor.Red;
                    Console.WriteLine("\nПОМИЛКА: Число занадто велике або занадто мале.");
                    Console.ResetColor();
                }
                finally
                {
                    // Блок finally виконується завжди
                    Console.WriteLine("\n--- Перевірка завершена ---\n");
                }

                // Запит на продовження
                Console.Write("Бажаєте вирішити ще одне рівняння? (y/n): ");
                string response = Console.ReadLine()?.ToLower();
                continueProgram = (response == "y" || response == "yes");
                Console.WriteLine();
            }

            Console.WriteLine("Програма завершила роботу.");
        }
    }
}
