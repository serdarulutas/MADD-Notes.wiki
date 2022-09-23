# Introduction

## printenv
`printenv` prints environment variables. Example:

> LOGNAME=serdarulutas
>
> USER=serdarulutas
>
> SHLVL=1
>
> PWD=/Users/serdarulutas
>
> OLDPWD=/Users


## export
`export` makes the variable available to the environment

example:
Step 1: `export T_SCREENS=5`
Step 2: `export T_NUMBER_OF_LINES=10`
Step 3: `printenv` to verify that they are added to the variable list

Result: 
> GREP_COLORS=mt=37;45
>
> T_SCREEN=5
>
> T_NUMBER_OF_LINES=10
>
> LANG=en_CA.UTF-8


# echo

`echo` can be used to display environmental variables

`echo T` will return a blank text. 

But `echo $T_SCREEN` will return `5`, the value of the variable

