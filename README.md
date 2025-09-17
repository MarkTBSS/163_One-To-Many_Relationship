```
npm install nodemon --save-dev
npm install express --save
npm install body-parser --save
npm install ejs --save
npm install mysql2 --save
npm install sequelize --save

change your database configuration in 
utils/database.js

# Run develope mode : nodemon app.js
npm start

# Run production mode : node app.js
npm run start-server

```
[POST] http://localhost:3000/admin/add-product
[GET] http://localhost:3000/products
[GET] http://localhost:3000/products/:productId

```