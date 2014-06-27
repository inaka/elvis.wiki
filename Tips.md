```erlang
15> compile:file("test/examples/fail_macro_names.erl", ['P', debug_info, verbose,report_errors,report_warnings, binary]).
{ok,[],
    [{attribute,1,file,{"test/examples/fail_macro_names.erl",1}},
     {attribute,1,module,fail_macro_names},
     {eof,6}]}
```