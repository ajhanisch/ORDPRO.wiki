# **Create**  
The examples within this category are used when you are looking to create orders from the required input files.  
  
* Single Directory Input  
  
```
ordpro.exe --input INPUT\2017_orders --output OUTPUT --create
```  
  
This command will process all required files within the 2017_orders directory, creating orders and the directory structure discussed above with the directory OUTPUT.  
  
* Multiple Directory Input  
  
```
ordpro.exe --input INPUT\2017_orders INPUT\2016_orders --output OUTPUT --create
```  
  
This command will process all required files within the 2017_orders and 2016_orders directories, creating orders within the directory OUTPUT. You can pass as many directories as you would like using this same method.  
  
# **Remove**  
The examples within this category are used when you are looking to remove orders from the required input files.  
  
* Single Directory Input  
  
```
ordpro.exe --input INPUT\2017_orders --output OUTPUT --remove
```  
  
This command will process all required files within the 2017_orders directory, removing orders within the OUTPUT directory.  
  
* Multiple Directory Input  
  
```
ordpro.exe --input INPUT\2017_orders INPUT\2016_orders --output OUTPUT --remove
```  
  
This command will process all required files within the 2017_orders and 2016_orders directories, removing orders within the directory OUTPUT. You can pass as many directories as you would like using this same method.  
  
# **Combine**  
The examples within this category are used when you are looking to create and combine orders from the required input files so the created orders can be immediately processed and uploaded into each individual's iPERMS.  
  
* Single Directory Input  
  
```
ordpro.exe --input INPUT\2017_orders --output OUTPUT --create --combine
```  
  
This command will process all required files within the 2017_orders directory, creating and combining orders within the OUTPUT directory.  
  
* Multiple Directory Input  
  
```
ordpro.exe --input INPUT\2017_orders INPUT\2016_orders --output OUTPUT --create --combine
```  
  
This command will process all required files within the 2017_orders and 2016_orders directories, creating and combining orders within the directory OUTPUT. You can pass as many directories as you would like using this same method.  
  
# **Cleanup**  
The examples within this category are used when you are looking to perform cleanup and maintenance on the OUTPUT\UICS and or OUTPUT\ORD_MANAGERS\ORDERS_BY_SOLDIER directories. You can pass both directories as `--input` or each separately as you desire. Different actions will be performed based on which one of the two directories you pass as input.  
  
If you pass OUTPUT\UICS as `--input` the following actions to clean up and perform maintenance include:  
1.	Determine inactive and active soldiers
2.	Inactive soldiers are removed from any/all UICS sub-directories.
3.	Active soldiers are consolidated from the many potential locations from which they exist within the UICS sub-directories into their most recent sub-directory (aka most recent unit) from which they had orders cut.
4.	Remove empty directories that are left behind during the removal and consolidation process.  
  
If you pass OUTPUT\ORD_MANAGERS\ORDERS_BY_SOLDIER directory as `--input` the following actions to clean up and perform maintenance include:  
1.	Determine inactive and active soldiers.
2.	Inactive AND active soldiers are consolidated from the many potential locations from which they exist within the OUTPUT\ORD_MANAGERS\ORDERS_BY_SOLDIER into their most recent sub-directory (aka most recent LAST_FIRST_MI___SSN directory) from which they had orders cut. This is important for this directory because people could have different last names, missing middle initials, etc., throughout the years that the orders were processed within Ordpro.  
  
 # **Notes**  
  
None of the usage examples included the use of `--verbose`. If you would like to see the details of Ordpro processing during run time, simply append `--verbose` to any command you pass to Ordpro. You will see the exact information that is being logged to the log file. As mentioned before, this will cause performance speed issues depending on the amount of orders being processed. If you are processing hundreds of thousands of orders, turning detailed verbosity on will slow overall performance speed down. If you are processing a daily batch of orders processed, no performance speed issues will be experienced.