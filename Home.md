Welcome to the Workbench wiki!

This is a scratchpad area to develop articles and documents which will later be moved to the workbench repository. And from there when the documents is finished to one of the other 10 repositories under DrCuis. The document will go into maintenance mode (i.e. direct edit in the target repository and/or pull requests). The wiki article content should then be deleted and replaced with a link to the place where the document has been placed. It is encouraged that the documents are signed.

So the documentation written here are notes about specific topics you are interested in and and work-in-progress for developing documents. The documents here are drafts.

You do not necessarily need to use this wiki. You may also contribute directly to one of the repositories which you see when going to https://github.com/DrCuis/

But using this wiki might facilitate the development of documentation. There is actually a lot of information scattered on the internet which just needs to be pulled together and adapted. 

## Documentation Challenges
Topics to work collaboratively, online, at documentation some important facet of Cuis
- [Compression](Compression)

## How-to guides

- [How_do_I_read_a_file_dragged_and_dropped_on_to_the_desktop](How_do_I_read_a_file_dragged_and_dropped_on_to_the_desktop)
- [How_to_use_sound](How_to_use_sound)
- [How_to_create_a_WAV_file_of_a_simple_melody](How_to_create_a_WAV_file_of_a_simple_melody)
- [How_to_install_StyledText](How_to_install_StyledText)
- [How_to_create_a_new_Morph_class](How_to_create_a_new_Morph_class)
- [How-to make a Cuis application multi-user](How_to_multi_user)

## References

- [Description of the Cuis launching procedure](Cuis_Launching_Procedure)
- [Description of Morphic canvas hierarchy](Morphic_Canvas_Hierarchy)

## Tutorial

- [Exploring XML](Exploring_XML)

## Notes

Add material here to be moved to another place later ...

### How do I retrieve the contents of a web page in Cuis?

Use the WebClient package:

````
Feature require: 'Webclient'.
(WebClient httpGet: 'http://www.cuis-smalltalk.org/') content 
````

[Sand Box](SandBox)
