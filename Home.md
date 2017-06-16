The object of this project is to develop a high level API for constructing html for a webpage in such a manner that the theme of the webpage (styles used, fonts used, color scheme used) is all predefined within the API and a user may free request any configuration of any element of the webpage. This way the API can be used to not only serve a home screen, but serve a home screen according to a user's preference. Theoretically a user may request a "page" that just renders one button, table, or other html object. This granular approach should make developing new pages much more fast paced.
The initial request for a page should look something like the following:

http://mysite.com/box:data{box:data{data_access.php}:style{style2.css}}:style{style1.css} (just an example, not a real link.)
This should render a generalized html "box" div with another "box". Lets call these box1 and box2 respectively.
Box2 should display the data provided by data_access.php, and style the html according to style2.css.
Box1 should display the data provided by the entire box2 object, and style the html according to style1.css.
(Any css should have it's scope restricted to the box it is immediately associated with.)

The plan is to stand this up initially with no predefined layout for a homepage. Then create javascript tools to edit the view and generate a new url based on the configuration of the page after a user has edited.
Then using MongoDB, record the users configuration so that their home screen may be loaded later without having to edit it again.