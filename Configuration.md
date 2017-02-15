The framework usage is mainly based on the configuration file, which specifies all information about the execution: the
desired task, method being used, dataset information, input and output files, evaluation settings, and other details. In
this way, no recompilation is necessary, such that the user is able to perform a totally different execution just by changing the configuration file.

Basically, values are attributed to parameters using the expression: _**PARAMETER = VALUE**_. Comments can be included using the character ``#``, such that all the text after it is ignored. The parameters and values are case sensitive.
You can write your configuration file following the [example available here](https://github.com/lucasPV/UDLF/blob/master/bin/config.ini).