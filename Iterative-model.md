<pre>
There are 3 levels of priority:
-Low: This iteration is the less priority level, and has to be implemented the lastest. We are going to assign the value 3 to the lower iteration level
-Medium: this kind of iteration must be implemented before the low level one and after High priority level.We are going to assign the value  2 to the lower iteration level
-High: this kind must be the first type of iteration implemented, and after every high priority level you continue with medium.We are going to assign the value 1 to the lower iteration level.
Here is the link for the planning we are going to follow:
<pre>
https://drive.google.com/open?id=1JKVP3qoSVUgKh48LEoATTzL925vxCsC8vo9MM-j5RBY


14/11/2019 16:00 Valentin Stoyanov VP Version 0.1.0
-Requirements complete for iteration 1 (Reserve)
--New Use case Reserve 
--Set priority level on reserve to high
--New Actor Mechanic
--Added description for Reserve and Mechanic
https://drive.google.com/file/d/1Gfmt5xnZIgQzuQ7vCKVFjZfOuOiQQpJd/view?usp=sharing

15/11/2019 14:00 Valentin Stoyanov VP Version 0.2.0
-Requierements fase complete for iteration 2 (Order Replacement Parts)
--Added new use case Order Replacement Parts
--Added specification and priority level on use case Order Replacements Parts
--Added new specification for Mechanic actor
-Analisys complete for iteratio 1 (Reserve)
--Added Analysis Class model for Use case Reserve
--Added EscAlt Reserve date already reserved
https://drive.google.com/file/d/10o6Xr6jMQ4U0yMlY4J6_smKa6UZMPT5K/view?usp=sharing

16/11/2019 10:05 Valentin Stoyanov VP Version 0.3.0
-Design completed for iteration 1 (Reserve)
--Added general class diagram
--Added an interface to give modularity
-Analysis completed for iteration 2 (Order Replacement Parts)
--Added Class Analysis Model for use case Order Replacement Parts
--Added EscPpal Order Replacement Parts
--Added EscAlt Order Replacement Parts | Part not avaliable
https://drive.google.com/file/d/1Nl-VaWHRp_kbcgMVgCUvil3AoTz-ZBuO/view?usp=sharing

16/11/2019 10:45 David Utrilla Patón VP Version 0.4.0
-Requirements completed for iteration 6 (Generate Bill)
--Added new use case "Generate bill"
--Added new actor "DDBB"
--Added description for "Generate bill" and "DDBB"
--Set priority level on "Generate bill"to high
https://drive.google.com/file/d/1Eu8-5NPHbqxpNVo4KJcUzq-eNMAqy__n/view?usp=sharing

17/11/2019 09:23 David Utrilla VP Version 0.5.0
-Analisis completed for iteration 6 (Generate Bill)
--Added comunnication diagram
--Added EscPpal Generate Bill
--Added EscPpal Generate Bill | No data
-Requirements completed for iteration 3 (Update Warehouse)
--Added new use case"Update warehouse"
https://drive.google.com/file/d/1OqOyvxamoDpLemSPSgxzzqAUupOq-O5x/view?usp=sharing

17/11/2019 12:50 Valentin Stoyanov VP Version 0.6.0
-Modified Use Case Diagram to fit Data Base
-Modified Analysis model for Order Replacement parts to fit data base as actor
-Design class diagram modified to implements Order Replacements Parts
-Implementation for reserve (iteration 1 completed and pushed to repository)
https://drive.google.com/file/d/1A2p50xd2iUzwwN7NMgTKvzQtuxd7S97F/view?usp=sharing

18/11/2019 10:04 David Utrilla VP Version 0.7.0
-Added EscPpal Update Warehouse
-Added EscPpal Update Warehouse | Same data
-Added the class diagram of iteration 6(Generate a bill) to the general class diagram
https://drive.google.com/file/d/1gScXcwHpgzyIQdNlsmJfcPpxBL7AKXG-/view?usp=sharing

18/11/2019 10:20 Valentin Stoyanov 
-Added new functionalities (it2) to branch features
-Added to development branch the finished implementation for it2
-Testing will be done Via maven 
--Added new dependecies for TestNG framework
	<dependency>
    <groupId>org.testng</groupId>
    <artifactId>testng</artifactId>
    <version>6.14.2</version>
</dependency>
--Tested it1 of src/test/java/it1_testing
-Pushed tested version to master branch 

18/11/2019 11:50 Ángel Gamero VP version 0.7.1
-Modified Use Case Diagram to fit Data Base
-Added New Actor Client
-Added Description for use case Make Payment
-Added Description for actor Client
https://drive.google.com/file/d/1Z-JvqPHuyKXa4vHKh93mINlZWCy9wT6N/view?usp=sharing

19/11/2019 09:05 Jose Antonio Arias Ramos VP version 0.8.0
-Added new Use Case called "Cancel Reserve".
-Set the priority level of "Cancel Reserve" to "High".
-Added new Description for "Cancel Reserve".
-Modified some mistakes from Use Case "Make Payment" which has a wrong Identificator from iteration 5 and it is in the 4th iteration.
https://drive.google.com/open?id=13FjPCHaZuKl4Hp9SFuXaETs_qNcjCvE5

19/11/2019 13:39 Valentin Stoyanov 
--Testing done for it2 Order Replacements Parts

19/11/2019 16:30 Ángel Gamero VP version 0.9.0
-Added EscPpal Payment
-Added EscAlt Payment Error
https://drive.google.com/file/d/1uT2xCvyImzi1srBSVIET7ZLBiGl8qQpF/view?usp=sharing

19/11/2019 17:40 David Utrilla VP version 0.10.0
-Added new class to general class diagram "Update_Manager"
-Added new method to DBBroker "update"
-Added the implementation of the iteration 6
https://drive.google.com/open?id=17MVdVRuVN7sdOhGP88sCW23mYBmWtxpG

20/11/2019 10:30 Ángel Gamero VP version 0.11.0
-Redesign EscPpal Payment
-Redesing EscAlt Payment Error
-Added new method payment to Interface
-Added new method PayCreditCard to Payment_Manager
https://drive.google.com/file/d/1fqYxI6yAfWZM-XK3Yz-DwnxFEaQKw7Ae/view?usp=sharing

20/11/2019 9:30 David Utrilla
-Added implementation of iteration 3 
-Added testing of the iteration 6

20/11/2019 12:05 Jose Antonio Arias Ramos VP version 0.12.0
-Added Analysis Diagram of "Cancel Reserve" Use Case from it05
-Added EscPpal Cancel Reserve
-Added EscAlt Cancel Reserve
https://drive.google.com/open?id=16lYKbCo79grTT_En3LnXNn3V59-FhqfJ

21/11/2019 9:40 David Utrilla 
-Added testing of the iteration 3

21/11/2019 12:07 Jose Antonio Arias Ramos VP verison 0.13.0
-Completed Design phase of iteration 05 (Cancel Reserve).
https://drive.google.com/open?id=1mmZsIrOsxDfcjjXDTC3QGhQ_ObKaOEch

22/11/2019 20:24 Jose Antonio Arias Ramos upload new commit in Java
-Added new Package called it05.
-Added new interface to it05 called interface_cancelReserve.
-Added new class to it05 called cancelReserve.
