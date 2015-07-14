Here are some rules that the contributors of this project are required to follow in order to have their pull-requests accepted.

#Project Conventions
##Who does what and in what order
##Naming conventions
##Documentation conventions
##Testing conventions
##Debugging conventions
#Language Restrictions
##No plain pointers

To ensure the safety of the code and a correct memory gestion (no memory leaks), we strongly discourage the use of plain pointers. For functions that needs to modify their arguments take them by (non const) reference.
If you need an actual pointer mechanism, please use some pointer facility of the standard library (such as shared_ptr or unique_ptr, depending on what you intend to do)

##No bitwise operations except && and ||


