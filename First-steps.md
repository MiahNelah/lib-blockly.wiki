Of course, this module will allow you to write macros without knowing anything about Javascript, but it is still necessary to understand some concepts. Fortunately, the visual editor makes the task much easier. It's a bit like doing a puzzle!

To help you create a macro, you will have access to blocks. I advise you to concentrate on the blocks in the "Foundry" category. The other categories are useful for classical algorithmic operations: condition, algebra, list management, etc. It's always useful, so here you go.

## Create a "Blockly" macro

Everything is done in this module not to alter the classic macros. In order to use this module, a macro must be explicitly declared as a "Blockly" macro. This is done very simply by selecting the "Blockly" value in the "Type" drop-down list in the macro window: 

![image](https://user-images.githubusercontent.com/1334405/171998070-c26360d7-6c2f-4299-9d52-c8328f1ad239.png)

You can build your macro from there.

# What is a block?

Before going any further, it is necessary to explain what a block is. A block represents a particular action of any type. It can be an action in Foundry (e.g. "Play a playlist"), a value ("Selected tokens") or any logic that allows you to build a minimally intelligent macro ("If ... Then ...").

## Notches

Every block has one or more notches, like on a puzzle piece. In order for two blocks to fit together, the blocks must logically have matching notches. There are four types of notches: 
 * the upper notch indicates that the block can (but does not have to) have another block before it that performs another operation
 * the lower notch indicates that the block can (but does not have to) have another block after it that performs another operation
 * the left notch indicates that the block returns a value. This can be text (e.g. the name of a scene), a number (e.g. the result of a dice roll), an object, a list of values (e.g. the result of a random table), etc. This value can then be reused by linking it to a right notch.
 * The right notch indicates that the block needs a value to function. For example, a block that hides a token on the stage needs to know which token it should hide.

The vertical notches thus translate a sequence of actions, whereas the horizontal notches translate the passage of values. Note that the notches are not necessarily on the sides of the block, but can also be inside them. Let's take the following example: 

![image](https://user-images.githubusercontent.com/1334405/171278876-1ba762f2-c517-4893-bcae-f3050de4bc3c.png)

We can see two holes in this block. However, the shape of these holes indicates that the block is waiting for values because we can see that there is a left notch. On this example, we could imagine putting a first block in the first hole giving a user, and another block indicating the scene on which we want to bring the players. The following example shows how to bring all the players on the active scene:

![image](https://user-images.githubusercontent.com/1334405/171279489-42baaa60-bdd4-4284-933f-bb68e11ba03a.png)


## Types of values

Now that you understand how the blocks fit together, it's time to look at the conditions under which nesting is possible.
It will happen that you will notice that a token does not nest even though you respect the notches. 

To explain this to you, here is a game you are certainly very good at 👍 

![image](https://user-images.githubusercontent.com/1334405/171280107-8ea5a2e3-9c64-4988-941a-e8699ce4b63e.png)

Well, it's exactly the same for blocks! Here is a small example in Foundry : 

![image](https://user-images.githubusercontent.com/1334405/171280499-7deefc9c-261e-4fc6-88f5-d93c43a45961.png)

We have three operations on the left ("Show tokens", "View scene" and "Ban player") and three values on the right ("Current scene", "Get user 'GameMaster'" and "Selected tokens"). Even try to link the "Show Scene" and "Selected tokens" blocks: Blockly will not link theses blocks.

From the title of each block, it becomes quite clear that it is not possible to ban the tokens or the current scene: it would not make sense. 

Keep in mind that these limitations are not there to annoy you, but simply to indicate that you want to perform an invalid operation to avoid an error at runtime. But in the end, how can we be sure what kind of value we need? You should refer to the documentation of the block in case of doubt to help you out.

## The documentation

⚠️ Since the module is under construction, the documentation is not up to date. 

Blockly is an interesting technology because it natively integrates the documentation. Just leave the mouse on a block for a few seconds to display a description of it: 

![image](https://user-images.githubusercontent.com/1334405/171282041-739d1ab7-932c-4b12-bdee-3be876aa568a.png)

You can also access a more complete documentation of this block by right clicking on it and then clicking on "Help" in the contextual menu.

# Editor's presentation

The editor is presented in two main sections: 
 * the large white space on the right represents your workspace. This is where you will manipulate all your blocks.
 * the left pane allows you to access all the blocks currently available and that you can use

Simply drag a block from the left pane onto the workspace to use it. If the block already exists on the workspace, you can also duplicate it by right clicking on it. The contextual menu also allows you to deactivate a block if you do not want to perform an operation anymore without completely deleting it from your workspace.

## Introduction of the categories

### Variables

This special category contains all the variables declared in your workspace. It also contains the usual operations to modify the value of a variable, but also blocks to retrieve the value of this variable.

### Functions

⚠️ This section will be written later, as the interest in this category is still too fable.

This special category contains all the functions declared in your workspace. 


### Math

This section contains all the usual mathematical operations. The first one, very useful, allows to define a numerical constant.

### Text

This section contains all the usual textual operations. The first one, very useful, allows you to define a textual constant.

### Control

This section is small but contains a very important block: the conditional block "If". This block allows you to perform certain actions only if a condition is met. The conditions are to be found in the Logic category.

### Logic

This section contains all the usual logic operations: value comparison, negation, etc. These blocks are to be used in conjunction with the control blocks.

### Loops

This section contains all the blocks that allow you to perform one or more actions in an iterative way on several values. Inside each of these blocks we can insert new blocks with vertical notches.

### List

This section contains the blocks for working with lists of values. This is very useful, for example to sort a list, to check that a value is present, etc. These blocks are often used with iterative blocks (see Loops).

### Foundry

This special section contains a lot of blocks dedicated to Foundry's own features. You will find several subcategories, each one corresponding to an element of the software: actors, tokens, scenes, etc. If possible, it is recommended to use as much as possible the blocks of this section and these sub-sections for your macros.

# A first example

Here is a first complete example: 

![image](https://user-images.githubusercontent.com/1334405/171286108-2a215831-8a07-4781-92b3-d8d2dc7d0355.png)

That's a lot of blocks at first glance! But if you break it down, you can see that it is not that complicated.
The first action is the "If" block. This one accepts in its right notch a condition. This condition is composed of three sub-blocks: 
 * "Get Users" allows you to retrieve all users currently connected to Froundry. This block therefore returns a list of users.
 * "... is empty" is a block allowing to know if a list of value (here "The users) is empty or not. The value returned is True or False.
 * "Not" allows you to reverse the value returned by "... is empty". But why do this ? Simply because there is no "... is not empty" block.

This first step allows to check that users are currently connected to Froundry. If this condition is verified, then the blocks inside the "If" block are executed. We have two here: "Pull to scene" and "Send message".

The "Pull to scene" block allows you to bring one or more users to the scene of your choice. It therefore needs to know two pieces of information that you can easily guess: 
 * the users to bring : here it is very simple, we take the block "Get users", it is all the connected users
 * the scene on which to import the players : "Get the scene 'Avernus'" allows us to retrieve the scene named "Avernus". The drop-down list here is dynamic and retrieves in real time the list of all the scenes in your world.

The "Send a message" block is very customizable. Indeed, instead of creating many different blocks depending on the situation, there is only one block that can be adjusted according to your preferences. You can create a default hidden message, change the type of message ("IC", "OCC", etc). Finally, you can provide via the right notch the text string that will be contained in the message. This text string can also be HTML. You might wonder why, in the case of the message to be displayed, you have to pass a block instead of having a field to fill in (like the presentation text just below). The reason behind this choice is that the content of the message is potentially very dynamic: it can be a text in your hand, but also the name of a player or a spell, the result of a die roll, etc. 
