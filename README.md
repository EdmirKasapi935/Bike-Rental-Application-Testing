This project aims to test the overall functionality of this application (or some specific parts of it). The methods of testing applied here are mainly Unit Testing and Integration Testing. The platform used for testing is JUnit4(Due to some dependency issues, JUnit5 didnt work).<br/>
Some adjustments were made by me in order to make the setup easier, the only thing neede to be done is to import the databases in XAMPP's MySQL.<br/>
Additionally, you may have to cange the username and password for the database in the DatabaseManager class' openConnection function accordingly(Only in case you don't want to use the root)<br/>
<img width="1918" height="1017" alt="image" src="https://github.com/user-attachments/assets/20cb68bd-b95b-465c-b661-eb0ff2808a74" /><br/>
if you wish to use the main database, simply replace the "TEST_DB_CONNECTION_URL" with "DB_CONNECTION_URL"<br/>
It is important to note that the code was changed in some places to make it more suitable and compatible for testing.<br>
Link to the original project: https://github.com/mahboube89/BikeRental-Java (You can find all information regarding the application and its scope here)<br>


