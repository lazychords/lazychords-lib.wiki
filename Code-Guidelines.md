Here are some rules that the contributors of this project are required to follow in order to have their pull-requests accepted.

#Project Conventions
##Who does what and in what order

In order to have the least bugs possible, here is the order in which things should be done. If one of the steps has already been done, just go to the next step.

1.    Creation of a new feature

    If you want to create a new feature (audio input for example), please make sure you have discussed it on the mailing list and have presented what you wanted to do. Then, once your request has been approved my the code manager, you may move on. If you have any non-trivial algorithms or need to use external librairies, it is important you mention it.

1.    Public interface of the feature

    You will need to suggest a public interface for your feature by providing the public interfaces of objects and functions through headers. Please focus on making it easy to use for the user of the feature and make it easily extendable. Of course, when having questions about the design choices, do not hesitate to ask the code manager. Before moving on to the next step, make sure you have the approval of the code manager.

1.    Implementing the feature

    If there is some algorithm you need to explain, or general performances choices that need to be explained, make sure you explain it in the structures part of the wiki. Then, do a first pass on the documentation to briefly explain what the functions/objects must do.
Then, any member of the project can try to implement those functions. A person who contributes on a function must follow the following order.

    2.    Start by adding to the documentation that you will implement that function and push it on git.
    2.    Code the function
    2.    Edit the documentation to make it precise

1.    Testing the feature

    The person testing a function must not have coded the function and must test the function only by looking at the documentation (not the code). If any questions arise when writting the tests, send an email to the author of the function and ask for precisions in the documentation. Once the tests are written, add your name as the one who has tested this function. If some tests fails, check your tests (only using the documentation as a reference), and if they keep failing, do not do anything, the author of the function will notice and try to correct it. If he thinks there is an error in your tests, he will send you an email.


##Naming conventions
##Documentation conventions
##Testing conventions
##Debugging conventions
#Language Restrictions
##No plain pointers

To ensure the safety of the code and a correct memory gestion (no memory leaks), we strongly discourage the use of plain pointers. For functions that needs to modify their arguments take them by (non const) reference.
If you need an actual pointer mechanism, please use some pointer facility of the standard library (such as shared_ptr or unique_ptr, depending on what you intend to do)

##No bitwise operations except && and ||


