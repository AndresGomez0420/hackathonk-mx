## What is the problem?.


Our project targets rural and urban communities to enable local purchases without the need for cash payments. Many times, local stores provide loans, which causes them to lack the income to restock their shelves. Also, due to their distance from major cities, foreign customers often cannot make purchases due to a lack of currency exchange, and in turn, they don't carry much cash on hand due to safety concerns.
### What technology will you use?


Frontend
We will develop the user interface with React, a JavaScript framework known for its efficiency in creating single-page applications (SPAs) and its ability to build reusable components. This ensures a fast and fluid user experience with a dynamic interface that adapts to client interactions.
Backend
The server and business logic will be built with Node.js, a JavaScript runtime environment that allows for high concurrency and efficient handling of input/output operations. This is ideal for our application, as it will process multiple transactions and user requests simultaneously.
Database
We will use PostgreSQL as our relational database. We chose PostgreSQL for its robustness, data integrity, and ability to securely handle large volumes of information. It is the perfect choice for managing accounting records and user data.


### What is the solution?
### Solution
The application will have two main interfaces: one for users (local and foreign) and one for merchants (stores and street vendors).
For Users: They will be able to buy products from local merchants and pay digitally. The application will facilitate payments with cards, integrating foreign currencies. Also, local users will be able to request micro-loans directly through the app to cover their purchases, eliminating the need to borrow from informal lenders.
For Merchants and Street Vendors: They will be able to register their businesses and products, manage inventory, and receive digital payments. The application will generate accounting records for all transactions, which will give them clearer and more secure financial control. Receiving payments from foreigners will be simplified, as the system will automatically convert the payment to their national currency.


### What are the benefits?
## Solution
The application will have two main interfaces: one for users (local and foreign) and one for merchants (stores and street vendors).
For Users: They will be able to buy products from local businesses and pay digitally, or with cash if they prefer. The application will facilitate payments with cards and will allow foreign customers to make secure transactions without the need to carry cash. Additionally, local users can request micro-loans directly through the app to cover their purchases, eliminating the need for informal lending.
For Merchants and Street Vendors: They can register their businesses and products, manage inventory, and receive digital payments. The application will generate accounting records for all transactions for clearer financial control. The system also has integrated currency exchange: a foreigner can pay with their digital currency, and the merchant will automatically receive the payment in their national currency, simplifying sales and eliminating currency exchange barriers.


### What is your simple architecture/stack?
Frontend
React: This is our choice for the frontend. Its focus on reusable components allows us to build dynamic and efficient user interfaces.
Backend
Node.js: It is responsible for the business logic. We use it for its ability to efficiently handle multiple concurrent connections, which is ideal for an application that will manage transactions in real-time. We will let the Interledger API handle the transactions.
Database
PostgreSQL: This is our database. We chose it for its robustness, data integrity, and security. It provides the reliability we need to manage user information and financial transactions.
Deployment
Docker: For deployment and orchestration, we use Docker. It allows us to package the application and the database in portable containers. This ensures that the application runs identically in any development or production environment, which simplifies scalability and maintenance.

### What are the essential functions?

1. User and Business Management
A robust system for users and merchants to register, log in, and manage their profiles securely.
    • Registration and authentication: Secure access to the application for users and store owners.
    • User profiles: A space where each person can view their purchase and loan history.
    • Business profiles: Merchants can register and manage their store, products, and contact information.
2. Payment and Currency Processing
This is the core of the application. It must be easy, secure, and reliable. This is where the integration with the Interledger API comes in.
    • Card and digital payments: The system must process credit/debit card transactions and digital payments.
    • Currency conversion: The application must detect the origin currency of a foreign payment and, through the Interledger API, automatically convert it to the merchant's local currency. This eliminates the need for merchants to handle cash in other currencies.
    • Transaction notifications: Both the buyer and the seller must receive real-time notifications about the status of the transaction.
3. Micro-loans and Financial Management
These functions are essential for the growth and sustainability of local businesses.
    • Loan application and management: Merchants must be able to apply for micro-loans to finance their purchases. The application should keep a record of payments and balances.
    • Accounting history: Every user and business must have access to a detailed record of all their transactions, payments, and collections.
    • Sales reports: Tools that allow merchants to generate financial reports for a clearer overview of their income.

### Who will be responsible for building what part?

###    • Andrés Gómez Abraham – (Leader): Database creation
 ###   • Pérez Oliver Caerlos Ernesto – (Presenter): Consumption of Interledger APIs from the backend
  ###  • Aguilar Pineda Alan Fernando – (Dev): Creating views
   ### • Barrientos Navarrete Antonio Ramsés – (Dev): Creating views 2



### Download the project Continue the repository with -git clone

-git clone 

### Install dependencies with
-npm install

### Start the project with 
npm start 


### Install the database with Docker
### Create the YAMEL

version: '3.8'
services:
  postgres:
    image: postgres:15
    container_name: hackathon
    environment:
      POSTGRES_USER: admin_hackathon
      POSTGRES_PASSWORD: hackathon0420!
      POSTGRES_DB: hackathon
    ports:
      - "5435:5432"
    volumes:
      - postgres_data:/var/lib/postgresql/data
 
volumes:
  postgres_data:
    driver: local

