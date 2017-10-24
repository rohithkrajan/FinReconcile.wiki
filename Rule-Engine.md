A simple a rule engine is developed to match the transactions for reconciliation. RuleEngine works as follows

* A RuleSet can be defined to match any field of a transaction.A simple rule will look like

`_ruleSet = new RuleSet(new PropertyRule[] {`
                `new PropertyRule("Id", "Equal", "Id") ,`
                `new PropertyRule("Amount", "Equal", "Amount"),`
                `new PropertyRule("ProfileName", "Equal", "ProfileName"),`
                `new PropertyRule("Description", "Equal", "Description"),`
                `new PropertyRule("Narrative", "Equal", "Narrative"),`
                `new PropertyRule("WalletReference", "Equal", "WalletReference"),`
                `new PropertyRule("Date", "Equal", "Date")`
            `});`

A Rule can be defined by anyone which should inherit IRule interface.

* any number of  RuleSetEvaluator can be used to compare two transactions

            `_reconcileEngine = new RuleSetEvaluator(_ruleSet);`
            `_reconciledResult=_reconcileEngine.Evaluate(trans1,trans2);`