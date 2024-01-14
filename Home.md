Welcome to the Octo-Pendant wiki!

Known issues and general notes and trouble shooting:

Known issues:

Symptom:
Screen touch response seems to not work, is really slow or you have to keep touching it over a few seconds to get it to respond. 

When looking at the serial output you will get an error message that includes "deserializeJson() failed:" 
This is an error coming from one of the API requests to OctoPrint. There is either a poorly formatted response being returned(unlikely) or the buffer for this request is too small for the returned content. 

It has been found that some systems will have a lot of Serial ports to list in the connection info response. This can cause an issue where the buffer for the response is not large enough to handle the response. A solve for this is to reduce the number of Serial ports listed in the response. 

This can be done by blacklisting any serial ports that you are not actively interested in. In Octoprint go to the settings/configuration dialog for "Serial Connection" This is the very top listed item on the left. 

In the black list text area, place the list of port paths that you want to remove. Remove all that you can. Be sure to not remove any that you are using since they will stop being available once you list them here. In my example case there were over 30 listed serial paths that are just not needed. Remove these and the Touch screen will stop outputting the error and start responding to touch again. 
