Welcome to the MonkeyCoder wiki!

# Variable manager
Let's consider Min Max algorithm which finds the minimum and maximum values in a collection of comparable items. The original version is as follows:

    public void Original_min_max_algorithm()
    {
        var collection = new[] { 1, 5, 6, 2, 9, 7, 3, 8, 4, 0 };
        var min = 10;
        var max = -1;

        foreach (var item in collection)
        {
            if (item < min)
                min = item;

            if (item > max)
                max = item;
        }

        AreEqual(0, min);
        AreEqual(9, max);
    }

Now, assume that we know that we should use `-1` and `10` numbers to initialize `min` and `max` variables at the beginning, but we are not sure (for the sake of this example) which value should be associated with each variable. That is, shall we assign `-1` to `min` and `10` to `max` or vice versa? To solve that issue, we are going to use variable manager factory.

At first, we need to create a container for `min` and `max` values:

    class Variables
    {
        public int Min { get; set; }
        public int Max { get; set; }
    }

The above container contains two public properties of type `int`, namely `Min` and `Max` that correspond to `min` and `max` variables that we've seen in the algorithm being considered. We are going to use these properties instead of predetermined values to initialize the variables:

    var min = vb.Min;
    var max = vb.Max;

The `vb` variable seen in the above code snippet stands for _Variable Bag_ and is of type `Variables` as it might have guessed. It will be filled up with all variations of possible values for `Min` and `Max` properties over the course of variable manager's iterations:

    foreach (var vb in vm)
    {
        // The original algorithm with variables
        // initialization replaced with values from vb properties
    }

The `vm` stands for _Variable Manager_ and it is just an `IEnumerable<Variables>` that contains all variations of all possible values for `Min` and `Max` properties. We create it using `VariableManagerFactory.Create` method, which is overloaded to cover simple and more complex scenarios. Here is the example of usage:

    var vm = VariableManagerFactory.Create<Variables>(
        new { Min = new[] { -1, 10 }, Max = { -1, 10 } });

Notice, that we used an anonymous type (but we could use a predefined type as well) that has properties of the same name as `Variables` type. The only difference is that we used a collection of `int` instead of just `int` as in case of `Variables`. Since possible values are the same for both properties, we can extract them to another variable:

    var possibleValues = new[] { -1, 10 };
    var vm = VariableManagerFactory.Create<Variables>(
        new { Min = possibleValues, Max = possibleValues });

What's left is to put almost intouched original algorithm into previously seen loop and check which variations make our algorithm giving expected results:

    public void Solves_min_max_algorithm_when_initial_values_are_missing()
    {
        var possibleValues = new[] { -1, 10 };
        var vm = VariableManagerFactory.Create<Variables>(
            new { Min = possibleValues, Max = possibleValues });

        var fails = new List<Variables>();
        var successes = new List<Variables>();

        foreach (var vb in vm)
        {
            var input = new[] { 1, 5, 6, 2, 9, 7, 3, 8, 4, 0 };
            var min = vb.Min;
            var max = vb.Max;

            foreach (var item in input)
            {
                if (item < min)
                    min = item;

                if (item > max)
                    max = item;
            }

            if (min == 0 && max == 9) successes.Add(vb);
            else fails.Add(vb);
        }
    }

You can find working test cases in `MonkeyCoder.Variables.Tests.MinMaxTests.cs` file.