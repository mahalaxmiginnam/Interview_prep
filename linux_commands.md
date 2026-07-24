# Linux terminal commands: 

# create directory at a shot
mkdir -p {arrays_and_hashing,two_pointers,sliding_window,stack,binary_search,linked_list,trees,tries,heap_priority_queue,backtracking,graphs,advanced_graphs,dynamic_programming,greedy,intervals,math_and_geometry,bit_manipulation}

# Create file 
touch linux_commands.md 

# oops! wanted to check if files exist else create!
touch Linux_commands.md Git_commands.md Python_tricks.md Complexity_cheatsheet.md DSA_patterns.md Interview_notes.md

# open and script files 
code linux_commands.md

# I want to now create complete folders for selected topic for my learning process. 

mkdir -p \
arrays_and_hashing/{basics,solutions} \
two_pointers/{basics,solutions} \
sliding_window/{basics,solutions} \
stack/{basics,solutions} \
binary_search/{basics,solutions} \
linked_list/{basics,solutions} \
trees/{basics,solutions} \
tries/{basics,solutions} \
heap_priority_queue/{basics,solutions} \
backtracking/{basics,solutions} \
graphs/{basics,solutions} \
advanced_graphs/{basics,solutions} \
dynamic_programming/{basics,solutions} \
greedy/{basics,solutions} \
intervals/{basics,solutions} \
math_and_geometry/{basics,solutions} \
bit_manipulation/{basics,solutions}

# I want to create basics folder for my notes for for quick reference and DSA problems  
find . -type d -name basics -exec touch {}/README.md {}/mental_model.md {}/notes.md {}/complexity.md {}/patterns.md \;

# imported python notebook from google colab now i need to move to it's own folders. will be using github codespaces from now on. 

mv current/file/path target/file/path

mv /workspaces/Interview_prep/DSA_Arrays_and_Hashing.ipynb /workspaces/Interview_prep/arrays_and_hashing/basics