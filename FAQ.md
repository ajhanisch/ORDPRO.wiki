# **What is Ordpro?** 
  
Ordpro is a python script built to automate the process of dealing with orders published from AFCOS.

# **Who uses Ordpro?** 
  
The results of Ordpro are used by every soldier in the state individually, unit administrators of every unit in the state, as well as state-level administrators. The users of Ordpro are the system administrators whom support the systems on which AFCOS and file servers hosting the output directory structure and its created orders as described in the **What does Ordpro actually do?** section below.

# **Why would I use Ordpro?**
   
You would use Ordpro if your state does not have currently have an automated or easy process for dealing with orders at the state level for all soldiers. 

# **How do I use Ordpro?**  
  
Ordpro is used very simply at the command line with simple and easy to use parameters. This allows system administrators to build Ordpro into their already existing service tasks to be performed on an incremental basis and or when orders are published and distributed.  
  
# **What does Ordpro actually do?**  
  
Ordpro uses `--input` to receive any number of input folders containing the files from AFCOS. Files include *r.reg, *m.prt, *c.prt, and *r.prt. The first three files listed previously are the only required files for proper Ordpro processing. Ordpro uses `--output` to determine where to create the directory structure from the files within `--input`. The directory structure created by Ordpro from files passed to `-–input` created on `-–output` are created in the structure as follows:  
  
[Created Directory Structure](https://github.com/ajhanisch/ORDPRO/blob/master/src/img/created_directory_structure.PNG)
  
At first look, the structure may seem confusing. Let’s break things down starting from the top and work our way down the levels:  
  
**ORD_MANAGERS:** 
Designed for state level administrators and other state level employees requiring access to all soldiers’ orders across the state in one place. This folder contains two (2) sub-folders, ORDERS_BY_SOLDIER and IPERMS_INTEGRATOR.  
  
[ORD_MANAGERS](https://github.com/ajhanisch/ORDPRO/tree/master/src/img/ord_managers.PNG)
  
**ORDERS_BY_SOLDIER:** 
Designed to hold all orders for all soldiers in the state in one location for the state level administrators. This folder is designed to hold a directory for each soldier processed in any/all order files from AFCOS. Each soldier’s directory is named accordingly: LAST_FIRST_MI___SSN. After any/all orders desired have been processed and cleaned using Ordpro, this folder will contain one folder for each SSN, and each folder will contain all of the SSN’s orders that were processed. When `--cleanup` is ran to determine inactive and active and move their orders to the most recent directory, directories are NOT removed from this directory as it is meant to be historical access to ALL processed orders through Ordpro for all soldiers at the state level.  
  
[ORDERS_BY_SOLDIER](https://github.com/ajhanisch/ORDPRO/tree/master/src/img/orders_by_soldier.PNG)
  
**IPERMS_INTEGRATOR:**
Designed to contain the edited and combined PERMS Integrator files, containing no more than 250 orders per file. The files are generated and named accordingly: YEAR_[order#_start]-[order#_end]. The year is the year of the orders being prepared for PERMS Integrator. The order#_start is the counted number of the first order in the batch. The order#_end is the counted number of the last order in the batch. Example scenario: If the directory or directories of order files you are processing contains three-hundred (300) orders from the year 2010 and passed the `-–combine` parameter, your date/time stamped folder will contain two (2) files. (1) Would be 2010_1-250.doc and (2) would be 2010_251-300.doc. Both will be ready to upload into PERMS Integrator immediately after processing.  
  
[IPERMS_INTEGRATOR](https://github.com/ajhanisch/ORDPRO/tree/master/src/img/iperms_integrator.PNG)
    
**ORD_REGISTERS:**
Designed to hold the original, historical orders files after they are distributed from AFCOS and processed by Ordpro. All original files will be moved here in their corresponding year after they are processed by Ordpro.  
  
[ORD_REGISTERS Structure](https://github.com/ajhanisch/ORDPRO/tree/master/src/img/ord_registers.PNG)  
[ORD_REGISTERS Directory Contents](https://github.com/ajhanisch/ORDPRO/tree/master/src/img/ord_registers_2.PNG)  
  
**UICS:** 
Designed to contain all UICS from any/all orders processed. Within the UICS will be the same soldier directories as ORD_MANAGERS with each soldier’s orders. After any/all orders have been processed and cleaned using Ordpro, the UICS directory will contain all units in the state that have had orders for soldiers in the current year, current year minus one, and current year minus two along with the soldiers that have had their last order cut in that UIC. If any soldier’s directory does not contain orders within the above mentioned time frame, they are considered inactive and they are removed from the UICS directory. The `--cleanup` parameter will also remove any/all empty soldier or UIC directories, so if soldier or UIC directories have not had orders processed from Ordpro within the above mentioned time frame, they will be removed from the UICS directory.  
  
[UICS](https://github.com/ajhanisch/ORDPRO/tree/master/src/img/uics.PNG)
  
# **What are some statistics or averages for the work Ordpro can do?**  
  
During development, twenty-two (22) years’ worth of orders were processed with the following statistics after using the following command with years 1995 - 2017 directories containing all orders for each year as `--input`:  
```
ordpro.exe --input 95-17_orders --output OUTPUT --create --combine --cleanup OUTPUT\UICS OUTPUT\ORD_MANAGERS\ORDERS_BY_SOLDIER
```
  
| Action | Directory | Folder Count | File Count |  
| -------|-----------|--------------|------------|  
| Create + Combine | UICS | 28,363 | 433,852 |  
| Cleanup | UICS | 3,182 | 203,170 |  
| Create + Combine | ORDERS_BY_SOLDIER | 13,124 | 433,852 |  
| Cleanup | ORDERS_BY_SOLDIER | 11,338 | 433,852 |  
  
Final results within the UICS directory:  
  
| UICs | Soldiers | Certificate Orders | Non-Certificate Orders | Total Orders |  
|------|----------|--------------------|------------------------|-------|  
| 65   | 3,117    | 75,776             | 127,394                | 203,170 |   
  
# **What do these statistics mean?**  
  
### Details  
  
We **automatically** processed twenty-two (22) years of orders for all individuals who have been in the SDNG during these times, initially resulting in the creation of nearly 900,000 orders, nearly 40,000 soldier directories. During this time we also prepared all twenty-two (22) years of orders for every soldier to be immediately uploaded into iPERMS. After the initial creation and combining processes, we also cleaned up the UICS of all INACTIVE soldiers and UICS, removing the empty directories left behind and organized every soldier currently in the SDNG into their most recent UIC with all of their orders in their named directory. We also organized every soldier in the ORDERS_BY_SOLDIER directory to their most recent LAST_FIRST_MI___SSN directory containing all of their orders. This is key for this directory since people may undergo name changes and orders could have been processed differently for different names, but SSNs for each soldier will always be the same. The created directory structure, after permissions have been applied by your state SA's, is accessible for all state level and unit level administrators to access all orders for the soldiers they need access to for orders.  
  
### **Summary**  
  
* Automatically processed twenty-two (22) years worth of orders  
* Automatically prepared twenty-two (22) years worth of orders for all soldiers in the SDNG for iPERMS upload
* Automatically created an organized directory structure accessible by state level administrators containing all historic orders for all soldiers in the SDNG
* Automatically created an organized directory structure accessible by unit level administrators for all soldiers currently in their unit in the SDNG
* Allows for continued automatic processing of daily batches of orders from AFCOS
* Allows for easy integration for SA scheduled task creation to process orders