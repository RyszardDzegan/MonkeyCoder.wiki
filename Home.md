Welcome to the MonkeyCoder wiki!

# How to find matching variables?
Use `VariableManagerFactory` class and one of its `Create` method.

Let's consider Min Max algorithm. The original version is:

    public void Original_min_max_algorithm()
    {
        var input = new[] { 1, 5, 6, 2, 9, 7, 3, 8, 4, 0 };
        var min = 10;
        var max = -1;

        foreach (var item in input)
        {
            if (item < min)
                min = item;

            if (item > max)
                max = item;
        }
    }

Now, assume that we know that we should use `-1` and `10` numbers to initialize `min` and `max` variables but we are not sure (for the sake of this example) which value should be associated with each variable. Therefore, we are going to use variable manager factory to solve this issue:

    class Variables
    {
        public int Min { get; set; }
        public int Max { get; set; }
    }

    public void Solves_min_max_algorithm_when_initial_values_are_missing()
    {
        var possibleValues = new[] { -1, 10 };
        var vm = VariableManagerFactory.Create<Variables>(new { Min = possibleValues, Max = possibleValues });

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

Notice, that we use `Variables` with two properties 'Min' and 'Max' that match seeking variables types. This class will be used to access our dynamicly populated variables duting iterations in type safe manner. The second step is to use `Create` method of variable manager factory and provision it with predefiner or anonymous type that has the same named properties like `Variables` class but instead of `int` it uses some sort of collection of `int`. These values will be used to populate related property during iterations. The third and last step is to use `foreach` or similar construct to perform iteration and get populated properties with all combinations of their possible values.