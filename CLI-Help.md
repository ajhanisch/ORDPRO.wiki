# **CONTENTS**  
*  [Home](https://github.com/ajhanisch/ORDPRO/wikis/Home)
*  [Setup](https://github.com/ajhanisch/ORDPRO/wikis/Setup)
*  [Features Help](https://github.com/ajhanisch/ORDPRO/wikis/Features)
*  [FAQ](https://github.com/ajhanisch/ORDPRO/wikis/FAQ)

Here you will find detailed information on the CLI version and all its parameters and switches.  
++ UNDER CONSTRUCTION ++  
  
# Parameters and Switches Descriptions
Below you will find all currently available optional and mandatory switches.
![remove](/uploads/df404feba76e8bd9f0d4e0fb04a864dd/remove.PNG)
# Most Common CLI Use
* Non-Verbose  
![remove](/uploads/e8fd56e3f0976cb5ac826bf0a272d5fc/remove.PNG)

* Verbose
  * Start (partial)  
![remove](/uploads/1089900e2557b814df64e1a8c22abce8/remove.PNG)
  
# Mandatory  
* Input directory  
  * Example: "\\\share\directory\input"
* Output directory 
  * Example: "C:\\temp\\OUTPUT"  
  
Both are mandatory for proper processing or orders. Both locations do not need to be within the same directory as ORDPRO. They can be locations on a file share or remote machine if needed. 
  
# Optional  
   
* Version Information 
   
Displaying ORDPRO version information is the same as most command line based scripts. Simply type `.\\ORDPRO.py --version`.
![remove](/uploads/b0eb06fdd11eb7b1805d621949e14a79/remove.PNG)
  
* Combine Orders  
  
Combine main order files processed with the use of `--input` and `--output` parameters. This will create batches of files containing no more than 250 orders from processing to be used by other departments. Example use: `.\ORDPRO.py --input \\input\path --output \\output\path -c`