## RuleEngine
 
a RuleEngine is used match the transactions for reconciliation. Following are the concepts used

* Rule -A Rule can be defined to apply any logic between any fields of Two transactions(Client and Tutuka)
* RuleSet -can contain single or multiple Rules which defines whether two transactions match.
* RuleEvaluator - evaluates a ruleset against two transaction and return if it can be reconciled or not.
* ReconcileEngine - will use any number of RuleEvaluators and reconcile a collection of client and tutuka transactions.First RuleEvaluator will take remove matched transactions,second RuleEvaluator goes through remain transactions and it goes on like this. 

A simple rule will look like

    IRule rule=new PropertyRule("WalletReference", "Equal", "WalletReference")    
    IRule rule2=new DateRule(3600);

There are already many types of Rules defined and you can easily build a custom rule by implementing the interface

1. PropertyRule - A property Rule can be used to define a match between two properties of Transaction



2. DateRule
3. PropertyFuzzyMatchRule 



and and you can add any number of custom rules 



You can any number of Rule to a RuleSet

`_ruleSet = new RuleSet(   
             new PropertyRule[] {new PropertyRule("WalletReference", "Equal", "WalletReference"),
             new PropertyRule[] {new PropertyRule("Amount", "Equal", "Amount")
            });`

A Rule can be defined by anyone which should inherit IRule interface.

* any number of  RuleSetEvaluator can be used to compare two transactions

            `_reconcileEngine = new RuleSetEvaluator(_ruleSet);`
            `_reconciledResult=_reconcileEngine.Evaluate(trans1,trans2);`