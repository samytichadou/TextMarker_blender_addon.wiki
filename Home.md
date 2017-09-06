TextMarker is a simple addon to store per text block markers with line and quickly jump from one to another

Features :

- Storing of Markers per text block, the markers are stored in the project
- text marker updating : find new line for existing markers. This feature uses block of 10 lines before and after current marker line. It analyses all possibilities in the text block (if line is redundant) and find the most consistent. This technique could lead to error in finding the line, but very rarely. The update operator also find erased lines, and tag them. You can also choose to ignore indentation while updating
- Create automatic markers with search for a particular theme. For example, all lines containing ### would be marked. It allow to add "chapters" by starting specific lines with specific terms
- Move quickly from a marker to another, simply by selecting a marker in the list with auto jump function, or manually, without it

Here's a quick [demonstration video](https://www.youtube.com/watch?v=53ZXxjtYpGk) 


