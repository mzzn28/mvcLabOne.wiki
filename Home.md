## Welcome to the mvcLabOne wiki!

# Part-1

Q:What	method	in	what	class	gets	called	when	you	run	your	application	and	it	displays	its firstpage?

Ans: Class homecontroller function 'actionresult index'

Q:What	port	is	your	application	running	on?

Ans: port:62895

Q:What	methods	get	called	when	you	click	on	the	“About”	and	“Contact	menu	items?

Ans: same home controller class has function call about and contact. 

# Part 2

Q: Explain	the	Default	route	in an	MVC	application	(controller,	action,	id).	Give	an	example controller name,action	name and a parameter.

Ans:Home, Index, id

Q: What	are	the	default	Controller	and	Action?

Ans: Home, Index

Q: What	are	two	different	ways	to	reach	action	methods	with	two	or	more	parameters? Describe	how	you	would	use	each.

Ans: You can pass as query string in url like "HelloWorld/Welcome?name=Scott&numtimes=4" or You may make a route for that action in RouteConfig file and access like a directory.

# Part 3

Q:What	is a shared view? Which	shared	view	are	you	using	in	your	application?

Ans: Shared view is the the view that is shared across other views, in this particular example layout.cshtml and error.cshtml are shared views.

Q: What is the View Bag?

Ans: its an object used to pass data from a controller to a view also It allows an object to have properties dynamically added to it. 

Q: What	does	the	@Html	directive	do?	What does the ActionLink method generate in your page?

# Part Four:

Q. What	is a DBSet<Movie>?	(use	the	C#	names	“generics”	and	“collection”)

Ans: its a generic  collection type of entity frame work  and will be used to hold our data objects during different operation in database like insert, update, delete etc.

Q. What	is	the	{get;	set;	}	syntax,	and	what	does	it	do?

Ans:It usually help to set and retrieve the values of different properties of an object for any class and 'movie' in this case, also called object initializers. You may access even the private variables of a class through getter and setter.

#Part Five:

Q. How	does	your	DBContext	derived	class	find	the	database?

Q. Where	are	ConnectionStrings	stored?

Ans: in web.config file

Q. What	is	the	format	for	a	connection	string?

Ans: name = "Con str name" providerName="System.Data.SqlClient" Connection string= "Data Source='DB Name, location/path';  Integrated Security=True; "

#Part Six:
Q. What	file	handles	validation	for	numbers	in	this	application?

Ans:

Q. What	is	the	razor	directive	to	repeat	each	movie?

Ans: @foreach (var item in Model) { }

Q. In	what	folder	is	your	database	stored?

Ans: App_Data

#Part Seven:

Q.Which	HTTP verb is used to load the Edit form?

Ans:  public ActionResult Edit(int? id); using the http get method(by default)

Q. Which HTTP verb is used to store updates?

Ans:  public ActionResult Edit([Bind(Include = "ID,Title,ReleaseDate,Genre,Price")] Movie movie); using the http post method.

Q. Name	4 Razor	directives that	can help build a form to edit an item in your model. Describe what each	of them	do.

1. editfor: create input box
2. validatemessagefor: pop up message if input not valid
3. labelfor: display label
4. beginform : start the form

#Part Eight:

Q. Does	the	Search	function	use	a	Get	or	a	Post?	Why?

Ans:get method is used as we are not modifying any information just filtering data.

Q. How	does	the	controller	filter	the	movie	results?

Ans: 1st selecting genre from drop down list, then searching the movie that contain the input string and match with genre. 

Q. How	does	the	controller	know	if	the	user	just	pressed	search	(or	looking	at	all	the	movies)?

Ans: we have added an html directive beginform and html tag input that is going to submit the string to our controller where it will be processed.
