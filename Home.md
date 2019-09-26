# Setup my first react project in mac


## Setup environment
 go to the terminal> 
1. sudo npm install -g create-react-app
2. npm create-react-app appName (sudo, if need for permition)
3. cd > appName > nom start
4. React open in > localhost:3000

## Necessary tutorials
1. Javascript tutorial for react developers
2. Object oriented programming in JavaScript
3. 
4. 

## React Extensions: 
Simple React Snippets
1. cc = class components
2. imrc = Import React/Component

## Bootstrap installation in react project
Install bootstrap > npm I bootstrap@latest
import "bootstrap/dist/css/bootstrap.css"; (index.js)


Create a counter app

1. Create a component in > src
    1. create > counter.jsx
    2. counter.jsx >
        1. import react component (imrc)
        2. Create class component (cc) 
            1. -Name the class component (Counter)
            2. - write the html code into the “return”
Note: 
1- once we make a component (i.e. Counter) we need the change the, we need to import the component (i.e. import Counter from "./components/counter") to the index.js
2- we also need to change the ReactDOM.render (App to i.e. Counter)