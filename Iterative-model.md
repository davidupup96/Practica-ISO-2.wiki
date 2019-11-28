
There are 3 levels of priority:<br/>
-Low: This iteration is the less priority level, and has to be implemented the lastest. We are going to assign the value 3 to the lower iteration level<br/>
-Medium: this kind of iteration must be implemented before the low level one and after High priority level.We are going to assign the value  2 to the lower iteration level<br/>
-High: this kind must be the first type of iteration implemented, and after every high priority level you continue with medium.We are going to assign the value 1 to the lower iteration level.<br/>
Here is the link for the planning we are going to follow:<br/>
https://drive.google.com/open?id=1JKVP3qoSVUgKh48LEoATTzL925vxCsC8vo9MM-j5RBY


14/11/2019 16:00 Valentin Stoyanov VP Version 0.1.0<br/>
-Requirements complete for iteration 1 (Reserve)<br/>
--New Use case Reserve <br/>
--Set priority level on reserve to high<br/>
--New Actor Mechanic<br/>
--Added description for Reserve and Mechanic<br/>
https://drive.google.com/file/d/1Gfmt5xnZIgQzuQ7vCKVFjZfOuOiQQpJd/view?usp=sharing

15/11/2019 14:00 Valentin Stoyanov VP Version 0.2.0<br/>
-Requierements fase complete for iteration 2 (Order Replacement Parts)<br/>
--Added new use case Order Replacement Parts<br/>
--Added specification and priority level on use case Order Replacements Parts<br/>
--Added new specification for Mechanic actor<br/>
-Analisys complete for iteratio 1 (Reserve)<br/>
--Added Analysis Class model for Use case Reserve<br/>
--Added EscAlt Reserve date already reserved<br/>
https://drive.google.com/file/d/10o6Xr6jMQ4U0yMlY4J6_smKa6UZMPT5K/view?usp=sharing

16/11/2019 10:05 Valentin Stoyanov VP Version 0.3.0<br/>
-Design completed for iteration 1 (Reserve)<br/>
--Added general class diagram<br/>
--Added an interface to give modularity<br/>
-Analysis completed for iteration 2 (Order Replacement Parts)<br/>
--Added Class Analysis Model for use case Order Replacement Parts<br/>
--Added EscPpal Order Replacement Parts<br/>
--Added EscAlt Order Replacement Parts | Part not avaliable<br/>
https://drive.google.com/file/d/1Nl-VaWHRp_kbcgMVgCUvil3AoTz-ZBuO/view?usp=sharing

16/11/2019 10:45 David Utrilla Patón VP Version 0.4.0<br/>
-Requirements completed for iteration 6 (Generate Bill)<br/>
--Added new use case "Generate bill"<br/>
--Added new actor "DDBB"<br/>
--Added description for "Generate bill" and "DDBB"<br/>
--Set priority level on "Generate bill"to high<br/>
https://drive.google.com/file/d/1Eu8-5NPHbqxpNVo4KJcUzq-eNMAqy__n/view?usp=sharing

17/11/2019 09:23 David Utrilla VP Version 0.5.0<br/>
-Analisis completed for iteration 6 (Generate Bill)<br/>
--Added comunnication diagram<br/>
--Added EscPpal Generate Bill<br/>
--Added EscPpal Generate Bill | No data<br/>
-Requirements completed for iteration 3 (Update Warehouse)<br/>
--Added new use case"Update warehouse"<br/>
https://drive.google.com/file/d/1OqOyvxamoDpLemSPSgxzzqAUupOq-O5x/view?usp=sharing

17/11/2019 12:50 Valentin Stoyanov VP Version 0.6.0<br/>
-Modified Use Case Diagram to fit Data Base<br/>
-Modified Analysis model for Order Replacement parts to fit data base as actor<br/>
-Design class diagram modified to implements Order Replacements Parts<br/>
-Implementation for reserve (iteration 1 completed and pushed to repository)<br/>
https://drive.google.com/file/d/1A2p50xd2iUzwwN7NMgTKvzQtuxd7S97F/view?usp=sharing

18/11/2019 10:04 David Utrilla VP Version 0.7.0<br/>
-Added EscPpal Update Warehouse<br/>
-Added EscPpal Update Warehouse | Same data<br/>
-Added the class diagram of iteration 6(Generate a bill) to the general class diagram<br/>
https://drive.google.com/file/d/1gScXcwHpgzyIQdNlsmJfcPpxBL7AKXG-/view?usp=sharing

18/11/2019 10:20 Valentin Stoyanov <br/>
-Added new functionalities (it2) to branch features<br/>
-Added to development branch the finished implementation for it2<br/>
-Testing will be done Via maven <br/>
--Added new dependecies for TestNG framework<br/>
	<dependency>
    <groupId>org.testng</groupId>
    <artifactId>testng</artifactId>
    <version>6.14.2</version>
</dependency><br/>
--Tested it1 of src/test/java/it1_testing<br/>
-Pushed tested version to master branch <br/>

18/11/2019 11:50 Ángel Gamero VP version 0.7.1<br/>
-Modified Use Case Diagram to fit Data Base<br/>
-Added New Actor Client<br/>
-Added Description for use case Make Payment<br/>
-Added Description for actor Client<br/>
https://drive.google.com/file/d/1Z-JvqPHuyKXa4vHKh93mINlZWCy9wT6N/view?usp=sharing

19/11/2019 09:05 Jose Antonio Arias Ramos VP version 0.8.0<br/>
-Added new Use Case called "Cancel Reserve".<br/>
-Set the priority level of "Cancel Reserve" to "High".<br/>
-Added new Description for "Cancel Reserve".<br/>
-Modified some mistakes from Use Case "Make Payment" which has a wrong Identificator from iteration 5 and it is in the 4th iteration.<br/>
https://drive.google.com/open?id=13FjPCHaZuKl4Hp9SFuXaETs_qNcjCvE5

19/11/2019 13:39 Valentin Stoyanov <br/>
--Testing done for it2 Order Replacements Parts<br/>

19/11/2019 16:30 Ángel Gamero VP version 0.9.0<br/>
-Added EscPpal Payment<br/>
-Added EscAlt Payment Error<br/>
https://drive.google.com/file/d/1uT2xCvyImzi1srBSVIET7ZLBiGl8qQpF/view?usp=sharing

19/11/2019 17:40 David Utrilla VP version 0.10.0<br/>
-Added new class to general class diagram "Update_Manager"<br/>
-Added new method to DBBroker "update"<br/>
-Added the implementation of the iteration 6<br/>
https://drive.google.com/open?id=17MVdVRuVN7sdOhGP88sCW23mYBmWtxpG

20/11/2019 10:30 Ángel Gamero VP version 0.11.0<br/>
-Redesign EscPpal Payment<br/>
-Redesing EscAlt Payment Error<br/>
-Added new method payment to Interface<br/>
-Added new method PayCreditCard to Payment_Manager<br/>
https://drive.google.com/file/d/1fqYxI6yAfWZM-XK3Yz-DwnxFEaQKw7Ae/view?usp=sharing

20/11/2019 9:30 David Utrilla<br/>
-Added implementation of iteration 3 <br/>
-Added testing of the iteration 6<br/>

20/11/2019 12:05 Jose Antonio Arias Ramos VP version 0.12.0<br/>
-Added Analysis Diagram of "Cancel Reserve" Use Case from it05<br/>
-Added EscPpal Cancel Reserve<br/>
-Added EscAlt Cancel Reserve<br/>
https://drive.google.com/open?id=16lYKbCo79grTT_En3LnXNn3V59-FhqfJ

21/11/2019 9:40 David Utrilla <br/>
-Added testing of the iteration 3<br/>

21/11/2019 12:07 Jose Antonio Arias Ramos VP verison 0.13.0<br/>
-Completed Design phase of iteration 05 (Cancel Reserve).<br/>
https://drive.google.com/open?id=1mmZsIrOsxDfcjjXDTC3QGhQ_ObKaOEch

22/11/2019 20:24 Jose Antonio Arias Ramos upload new commit in Java<br/>
-Added new Package called it05.<br/>
-Added new interface to it05 called interface_cancelReserve.<br/>
-Added new class to it05 called cancelReserve.<br/>
