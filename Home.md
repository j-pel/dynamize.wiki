#Presenting adjust.js wiki

The aim of this project is to collect small, independient and self contained javascript tools to provide specific functionality to web applications.

In normal conditions, the tools are going to work well in any HTML5 based development project, but this is not considered a specific goal of the project.

The tools are too specific for user interaction in a web browser, but if needed, they coud be used with any javascript environment that supports the DOM such as Phantom in node.js.

##Design considerations
* Each javascript file shall be independient from each other.
* All tools shall be additive and work properly if used in the same application.
* Each javascript file must be contained in a closure to avoid polluting the namespace.
* The tools must work properly on any standards compliant browser. Supporting legacy browsers is not to be pursued.