## Concept
For the Conversation Template, we want to design something to invoke people’s emotions and empathy. It creates a sense of opening up new conversations and a change of perspective when offering their opinions. The main bubble is the interface of one who wants to seek help to solve his/her problems or wants to share some interesting stories that happen around his/her life. The other four bubbles provide people responses, which lets users give him/her help or suggestions. 
![](https://github.com/TheOtherSide2020/TheOtherSide/blob/master/Images/conversation-final.png)

## Mechanics
### Number of User(s)
1
### Expected Time Length of each Experience
60s Interaction Time
### Expected Frequency
Weekly, Daily
### Flow
* Main Bubble
  * Idle
    1. Display the question
  * Loading
    1. Maintain the same as the idle state
    2. Continue the typing effect from the idle state if unfinished; stop looping once fully displayed
  * Reacting
    1. Maintain the same as the loading state until checkmark is shown in option bubble
    2. Scroll up with selected option text
    3. Wait for x seconds
  * Result Display
    1. Scroll up with result text
* Option Bubbles
  * Idle
    1. All touchpoints enabled
  * Loading
    1. Other touchpoints except the currently active one are disabled
    2. The text message response starts filling horizontally from left
  * Reacting
    1. The text message response fades out
    2. Checkmark indicated “message sent” is shown in filling animation
  * Result Display
    1. Maintain the same as reacting state


## Art Style
### Reference
* https://dribbble.com/shots/9518152-Conversations-Guide
* https://dribbble.com/shots/4672838-Chat-animation


## Restrictions