using System;
using System.Collections.Generic;

// Product class
class House
{
    private List<string> parts = new List<string>();

    public void Add(string part)
    {
        parts.Add(part);
    }

    public void Show()
    {
        Console.WriteLine("House parts:");
        foreach (var part in parts)
        {
            Console.WriteLine($"- {part}");
        }
    }
}

// Builder interface
interface IHouseBuilder
{
    void BuildWalls();
    void BuildRoof();
    void BuildWindows();
    House GetResult();
}

// Concrete Builder
class WoodenHouseBuilder : IHouseBuilder
{
    private House house = new House();

    public void BuildWalls()
    {
        house.Add("Wooden Walls");
    }

    public void BuildRoof()
    {
        house.Add("Wooden Roof");
    }

    public void BuildWindows()
    {
        house.Add("Glass Windows");
    }

    public House GetResult()
    {
        return house;
    }
}

// Director
class Director
{
    private IHouseBuilder builder;

    public Director(IHouseBuilder builder)
    {
        this.builder = builder;
    }

    public void ConstructHouse()
    {
        builder.BuildWalls();
        builder.BuildRoof();
        builder.BuildWindows();
    }
}

// Client code
class Program
{
    static void Main(string[] args)
    {
        // Create builder
        IHouseBuilder builder = new WoodenHouseBuilder();

        // Create director and build house
        Director director = new Director(builder);
        director.ConstructHouse();

        // Get the final product
        House house = builder.GetResult();
        house.Show();
    }
}
