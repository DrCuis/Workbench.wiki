Welcome to the Technical wiki!

This is a scratchpad area to develop articles and documents which will later be moved to the repository.
The documentation written here is Work-In-Progress - drafts.

## How-to guides

- [How_do_I_read_a_file_dragged_and_dropped_on_to_the_desktop](How_do_I_read_a_file_dragged_and_dropped_on_to_the_desktop)
- [How_to_use_sound](How_to_use_sound)
- [How_to_create_a_WAV_file_of_a_simple_melody](How_to_create_a_WAV_file_of_a_simple_melody)
- [How_to_install_StyledText](How_to_install_StyledText)
- [How_to_create_a_new_Morph_class](How_to_create_a_new_Morph_class)
- [How-to make a Cuis application multi-user](How_to_multi_user)

## References

- [Description of the command line options when starting Cuis](Command_Line_Options)
- [Description of the Cuis start-up sequence](Cuis_Startup_Sequence)

## Tutorial

- [Exploring XML](Exploring_XML)

## Notes

Add material here to be moved to another place later ...

### How do I retrieve the contents of a web page in Cuis?

Use the WebClient package:

````
(WebClient httpGet: 'http://www.cuis-smalltalk.org/') content 
````
