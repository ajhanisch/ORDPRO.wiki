# **What is Ordpro?** 
  
Ordpro.py is a python script built to automate the process of dealing with orders published from AFCOS.

# **Who uses Ordpro?** 
  
The results of Ordpro are used by every soldier in the state individually, unit administrators of every unit in the state, as well as state-level administrators and fund managers. The users of Ordpro are the system administrators whom support the systems on which AFCOS and file servers hosting the output directory structure and its created orders as described in this document above.

# **Why would I use Ordpro?**
   
You would use Ordpro if your state does not have currently have an automated or easy process for dealing with orders at the state level for all soldiers. 

# **How do I use Ordpro?**  
  
Ordpro is used very simply at the command line with simple and easy to use parameters. This allows system administrators to build Ordpro into their already existing service tasks to be performed on an incremental basis and or when orders are published and distributed.  
  
# **What are some statistics or averages for the work ordpro.py can do?**  
  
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
  
| UICs | Soldiers | Certificate Orders | Non-Certificate Orders | Total |  
|------|----------|--------------------|------------------------|-------|  
| 65   | 3,117    | 75,776             | 127,394                | 203,170 |   
  
# **What do these statistics mean?**  
  
Simply put it means we **automatically** processed twenty-two (22) years of orders for all individuals who have been in the SDNG during these times, initially resulting in the creation of nearly 900,000 orders, nearly 40,000 soldier directories. During this time we also prepared all twenty-two (22) years of orders for every soldier to be immediately uploaded into iPERMS. After the initial creation and combining processes, we also cleaned up the UICS of all INACTIVE soldiers and UICS, removing the empty directories left behind and organized every soldier currently in the SDNG into their most recent UIC with all of their orders in their named directory. We also organized every soldier in the ORDERS_BY_SOLDIER directory to their most recent LAST_FIRST_MI___SSN directory containing all of their orders. This is key for this directory since people may undergo name changes and orders could have been processed differently for different names, but SSNs for each soldier will always be the same. The created directory structure, after permissions have been applied by your state SA's, is accessible for all state level and unit level administrators to access all orders for the soldiers they need access to for orders.  
  
# **Key Statistic Points:**  
* Automatically processed twenty-two (22) years worth of orders  
* Automatically prepared twenty-two (22) years worth of orders for all soldiers in the SDNG for iPERMS upload
* Automatically created an organized directory structure accessible by state level administrators containing all historic orders for all soldiers in the SDNG
* Automatically created an organized directory structure accessible by unit level administrators for all soldiers currently in their unit in the SDNG