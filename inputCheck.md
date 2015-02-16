inputCheck(tableOfVariables,tableOfCorrectTypes,whatFunctionYourIn)
Returns: **True **if all the variables are **NOT** the correct types, **NIL** if the variables **ARE** the correct types
tableOfVariables - A table containing variables you want to check their types
tableOfCorrectTypes - A table containing the correct types of varaibles you want. If you will accept multiple variables, make another table and put each type. Ex: {"number",{"number","nil"}} would accept only number on the first variable, but number or nil on the second one.
whatFunctionYourIn - The function your in. Should be a string.