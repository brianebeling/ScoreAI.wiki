# Code examples

    public class Program
    {
        private static void Main(string[] args)
        {
            var client = new AIClient();
            var selector = new HighestScoreWinsSelector();
            var qualifierA = new SumOfChildrenQualifier();
            var qualifierB = new AllOrNothingQualifier();
    
            client.RootSelector = selector;
    
            qualifierA.AddScorer(new ExampleScorer(0)); 
            qualifierA.AddScorer(new ExampleScorer(5));
            qualifierA.SetAction(new ExampleAction("Qualifier A choosen!");
    
            qualifierB.AddScorer(new ExampleScorer(5000)); 
            qualifierB.AddScorer(new ExampleScorer(0));
            qualifierA.SetAction(new ExampleAction("Qualifier B choosen!");
    
            selector.AddQualifier(qualifierA);
            selector.AddQualifier(qualifierB);
            
            client.Tick();
        }
    }
    
    public class ExampleScorer : IScorer
    {
        private int number;
    
        public ExampleScorer(int number)
        {
            this.number = number;
        }
    
        public float Score()
        {
            return number;
        }
    }

    public class ExampleAction : IAction
    {
        private string value;
     
        public ExampleAction(string value)
        {
             this.value = value;
        }

        public void Execute()
        {
            Console.WriteLine(value);
        }
    }

Output: Qualifier A choosen!

Because QualifierA scored a total of 5. But QualifierB is an AllOrNothingQualifier and one score was 0, so the whole qualifier is 0.