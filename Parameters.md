# **Optional**  
Parameters within this category are fairly standard for most programs out there. Allowing the user to present the help menu and program version. `--verbose` allows the user to turn on detailed console verbosity. **Note to user: This may impact program performance depending on the amount of orders processed.**
 
```
-h, --help            show this help message and exit
--verbose             Enable detailed script console verbosity.
--version             show program's version number and exit
```  
  
# **Processing**  
Parameters within this category are used for processing of orders from their original files from AFCOS. Processing options include those listed below.  
  
```
  --combine             Combine orders from --input for PERMS Integrator.
                        Orders from --input are created and combined into
                        files containing no more than 250 per file for input
                        into other systems.  
  
  --create              Process orders from --input. Processed orders are
                        placed in the created directory structure in --output.  
  
  --input \\SHARE\INPUT [\\SHARE\INPUT ...]
                        Input directory or directories containing required
                        files (*r.reg, *m.prt, *c.prt). You can pass multiple
                        file paths at once to process multiple batches of
                        orders.  
  
  --output \\SHARE\OUTPUT
                        Output directory to create orders in. Created
                        directory structure is as follows: .\OUTPUT\UICS
                        containing all UICS processed from --input, designed
                        for unit administrators to retrieve orders for their
                        soldiers quickly. As well as
                        .\OUTPUT\ORD_MANAGERS\ORDERS_BY_SOLDIER containing all
                        SOLDIER_SSN directories from --input only, no UICS.
                        Designed for state level administrators and fund
                        managers to access all unit soldiers in one location.
                        Finally .\OUTPUT\ORD_MANAGERS\IPERMS_INTEGRATOR
                        containing combined order files from --combine.  
  
  --remove              Remove orders from --input within --output. Inverse of
                        --create, used to remove orders in the case of errors
                        or undesired orders processed.
```  
  
# **Auditing**  
Parameters within this category are used for reporting and auditing the created directory structure and files after initially building processing has happened. Auditing options include those listed below.  
  
```  
  --cleanup \\SHARE\OUTPUT\UICS [\\SHARE\OUTPUT\UICS ...]
                        Determine inactive (retired, no longer in, etc.) and
                        active soldiers. Remove inactive orders and
                        directories. Inactive is considered SOLDIER_SSN
                        directories without orders cut from current year to
                        current year minus two years. Automatically
                        consolidate active soldiers orders spanning multiple
                        years and directories into most recent directory. If
                        UICS directory is given, inactive WILL be removed and
                        consolidation by SSN will happen. If
                        ORD_MANAGERS\ORDERS_BY_SOLDIER is given, inactive will
                        NOT be removed and consolidation by SSN will happen.
                        You can pass UICS and ORDERS_BY_SOLDIER as input if
                        desired.  
  
  --uic \\SHARE\OUTPUT\UICS
                        Present number of UICs within output directory.  
  
  --soldier \\SHARE\OUTPUT\UICS
                        Present number of soldiers within output directory.  
  
  --cert \\SHARE\OUTPUT\UICS
                        Present number of certificate orders within output
                        directory.  
  
  --main \\SHARE\OUTPUT\UICS
                        Present number of non-certificate orders within output
                        directory.  
  
  --report \\SHARE\OUTPUT\UICS
                        Present number of UICs, soldiers, certificate, and
                        main orders within output directory.
```  
  
# **Searching**  
Parameters in the category are used for searching through and performing specific actions on the orders found. Searching options include the those listed below. **Note to user: this section is still under development. The actions are not currently performing their action. I am working to get the current set of actions working as well as adding any additional actions that may be thought of down the line.**  
  
```  
  --action {remove,print,combine,move}
                        Perform [ACTION] on results found by --search.  
  
  --path PATH [PATH ...]
                        Path to search for orders in. Typically .\OUTPUT\UICS.  
  
  --search CRITERIA [CRITERIA ...]
                        Search for orders by name, ssn, etc. You can use
                        multiple criteria search for. Typically by name
                        LAST_FIRST_MI or ssn 123-45-6789.  
```