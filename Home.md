Welcome to the WitchCoder wiki!

# Snippets
```
rails g model Cases problem:references input:text expected:text

rails g model Attempts user:references problem:references  language:string code:text  result:string  answer_time:integer

rails g model AttemptCases  attempt:references  case:references  exec_time:integer  exec_mem:integer  result:string

rails g controller Attempts new create index show

rails g migration add_actual_to_attempt_cases actual:text
```