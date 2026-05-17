1.Initialize a project with npm -> npm init -y

2.express install-> npm i express


1.dynamic routing:
  dynamic routing --> app.get('/profile:(variablename)',function(req,res){
    res.send("jkbkihci");
  })
  how to get data coming  from frontendto backend route
2.setting up parsers for form
   app.use(express.json());  ---> JSON parser
   app.use(express.urlencoded({extended:true})); ---->HTML form parser
3.setting up ejs for ejs pages
   install ejs from npm packages -> npm i ejs
   set up ejs as  a view engine
4.setting up public static files ---> make public folder
                                      give path using path.join
                                      here all the static files i.e the frontent will be stored
