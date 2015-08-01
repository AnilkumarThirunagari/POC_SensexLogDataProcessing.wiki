POC 3 – SensexLogData Processing POC
------------------------

Input Format - .pdf

SENSEXID	SENSEXNAME	TYPEOFTRADING	SENSEXLOC	OPEN_BALANCE	CLOSING_BAL	FLTUATION_RATE

121213	NSE_Sensex_Report	Daily	NewDlihi	29525	29800	10

like the above please create 3000 records on your own

NOTE: TYPEOFTRADING can be  - DAILY,SHORTTERM,LONGTERM , SIP

REQUIREMENT:
------------

  1. take the complete PDF Input data on HDFS
  
  2. Develope a Map Reduce Use Case to get the below filtered results
     from the HDFS Input data(Excel data)

     If TYPEOFTRADING is -->'SIP'

          - OPEN_BALANCE > 25000 & FLTUATION_RATE > 10  --> store "HighDemandMarket"
          -CLOSING_BALANCE<22000 & FLTUATION_RATE IN BETWEEN 20 - 30  --> store "OnGoingMarketStretegy"
          
          
     If TYPEOFTRADING is -->'SHORTTERM
    
          - OPEN_BALANCE < 5000 --> store "WealthyProducts"
          - SensexLoc --> "NewYork OR California"  --> “ReliableProducts

    else
         
          store in "OtherProducts"


  NOTE: In the mentioned file names only 6 outputs have to be generated


  3. Develop a PIG Script to filter the Map Reduce Output in the below fashion

       - Provide the Unique data

       - Sort the Unique data based on SensexID.

  4. EXPORT the same PIG Output from HDFS to MySQL using SQOOP

  5. Develop a Dashboard solution using either Structs or Springs framework

     to see the results in a Reporting Manner
  
  6. Store the same PIG Output in a HIVE External Table
