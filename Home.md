# An experiment in code generation
The aim is to "reproduce" the NHS Choices "myth buster" tools in a non-Flash format, e.g. JavaScript/JQuery, using code generation via Ruby.  The purpose is to explore code generation and DSLs in Ruby rather than produce a near-exact, or even pretty, clone of the Flash tool.

## The Alcohol myth buster tool
![Intro screen](//raw.github.com/wiki/ullet/nhs-tool-codegen/images/ss/intro.png)  
Each tool has a short list of links to related information.  These links can be accessed at any point in the quiz by clicking the "i" icon in the top-right corner.  Clicking back will return the player to the previous point in the quiz.  
![More info links](//raw.github.com/wiki/ullet/nhs-tool-codegen/images/ss/more_info.png)  
![Question 1](//raw.github.com/wiki/ullet/nhs-tool-codegen/images/ss/question_1.png)  
![Answer 1](//raw.github.com/wiki/ullet/nhs-tool-codegen/images/ss/answer_1.png)  
![Question 2](//raw.github.com/wiki/ullet/nhs-tool-codegen/images/ss/question_2.png)  
...  
  
![The last screen](//raw.github.com/wiki/ullet/nhs-tool-codegen/images/ss/the_end.png)