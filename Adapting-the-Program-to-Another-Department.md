# Changing the Department

This will be a difficult task, as the fact that it uses the physics website is baked into the program itself, but it is not impossible. You will have to be mindful about what you change, otherwise it will result in an inoperable program. The following are the variables you will need to change in order to make this work for a different department, by class file.

## Program.cs

`string eventsUrl = "http://events.umich.edu/group/1965/rss?v=2&html_output=true"`

This is the link to the RSS feed listed on the Physics website under all-events. Change this to the RSS feed of whatever department you'd like.