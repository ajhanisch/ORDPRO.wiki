# **CONTENTS**  
*  [Home](https://gitlab.com/ajhanisch/ORDPRO/wikis/Home)
*  [Setup](https://gitlab.com/ajhanisch/ORDPRO/wikis/Setup)
*  [CLI Help](https://gitlab.com/ajhanisch/ORDPRO/wikis/Command-line-interface)
*  [FAQ](https://gitlab.com/ajhanisch/ORDPRO/wikis/Frequently-asked-questions)

Here you will find detailed overview of the features of ORDPRO. 

# Features Included    
   
*  Logging.   
  
ORDPRO performs very detailed logging regardless of verbosity level used during processing. The log file will contain as detailed information as possible and will be the best place to check for troubleshooting and script processing details. Logging line structure is [time/date] [log_level] [message]. Log levels are as follows [INFO], [WARN], [ERROR], [FATAL], [DEBUG].
  
*  Verbosity.  
  
Verbosity within ORDPRO is defined by use or omission of `--verbose`. If `--verbose` is used, detailed script processing is output to screen and log file. Without `--verbose`, detailed script processing will only go to the log file. Regardless of verbosity level chosen at run time, the same detailed information will be in the log file for troubleshooting if necessary and to gain more knowledge of ORDPRO processing.   
  
Example: `.\ORDPRO.ps1 "C:\temp\INPUT" "C:\temp\OUTPUT" --verbose`