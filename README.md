## Powershell basic fundamentals
- Powershell commands are known as cmdlets (pronounced command-lets).

-=-=-=-=-=-=-=-=-=-=-=-=-=-

## Basic syntax (Verb-noun)

## Get-Content
- Retrieves(gets) the content of a file and displays it in the console.

-=-=-=--=-=--=--=-=--=-=-=-

## Basic Cmdlets

## Get-Command
- Lists all available commands on the current console.

## Get-Command -CommamndType "Chosencmdlet"
- Filters the list of commands based on displayed property value aka "Chosencmdlet".

## Get-Help
- It provides detailed information about cmdlets, including usage, parameters, and examples.

## Get-Alias
- Lists all available alias.
*Aliases are shortcuts or alternative names for cmdlets.
Example: cd is an alias for Set-Location.

-=-=-=-=-=-=-=-=-=-=--=-=-=-

## File navigation

## Get-ChildItem
- Lists files and directories in a location specified with the -Path parameter.
- If no Path is specified, the cmdlet will display the current working directory.

## Set-Location
- Changes the current directory, bringing us to the specified path.
- Similar to the cd command in command prompt.

## New-Item
- Create a new item in powershell
- Need to also specify the Path of the item and its type (wether it's a file or directory).

-=-=-=-=-=-=-=--=-=-=-=-=-=-=-=-

## Useful Cmdlets

## Find-Module
- To search for online modules(collection of cmdlets)

## Cmdlets -Property "chosen*"
- to search modules with a similar name to the "chosen" and appending a * to the partial "chosen".

## Install-Module
- Begins download and installation of chosen module.

-=--=-=-=-=-=-=-=-=-=-=-=-=-

## Notes
I will continue to add to this repo as my journey progresses in powershell.
