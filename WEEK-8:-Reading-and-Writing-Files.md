<html><head></head><body><h3><strong>Basic File System Manipulation in Python: Reading and Writing Files</strong></h3>
<p>Python provides built-in functions to read and write files, making file system manipulation straightforward. The <code inline="">open()</code> function is primarily used for handling files, allowing various modes such as reading, writing, and appending.</p>
<hr>
<h2><strong>1. Opening a File</strong></h2>
<p>Before reading or writing a file, it must be opened using the <code inline="">open()</code> function.</p>
<pre><code class="language-python">file = open("example.txt", "r")  # Open file in read mode
</code></pre>
<p>The <code inline="">open()</code> function takes two parameters:</p>
<ul>
<li><strong>Filename</strong> (e.g., <code inline="">"example.txt"</code>)</li>
<li><strong>Mode</strong> (e.g., <code inline="">"r"</code> for reading)</li>
</ul>
<h3><strong>Modes in <code inline="">open()</code></strong></h3>

Mode | Description
-- | --
"r" | Read mode (default); file must exist
"w" | Write mode; creates file if it doesn’t exist, overwrites if it does
"a" | Append mode; adds data to an existing file
"r+" | Read and write mode
"w+" | Read and write mode; overwrites file
"a+" | Read and append mode


<hr>
<h2><strong>2. Writing to a File</strong></h2>
<p>To write to a file, use the <code inline="">"w"</code> or <code inline="">"a"</code> mode along with <code inline="">write()</code> or <code inline="">writelines()</code>.</p>
<h3><strong>Example: Writing to a File</strong></h3>
<pre><code class="language-python">with open("example.txt", "w") as file:
    file.write("Hello, world!\n")
    file.write("This is a sample text file.")
</code></pre>
<ul>
<li><strong><code inline="">write()</code></strong>: Writes a single string to the file.</li>
<li><strong><code inline="">writelines()</code></strong>: Writes multiple lines from a list.</li>
</ul>
<h3><strong>Example: Writing Multiple Lines</strong></h3>
<pre><code class="language-python">lines = ["First line\n", "Second line\n", "Third line\n"]
with open("example.txt", "w") as file:
    file.writelines(lines)
</code></pre>
<hr>
<h2><strong>3. Reading from a File</strong></h2>
<p>To read a file, use the <code inline="">"r"</code> mode with <code inline="">read()</code>, <code inline="">readline()</code>, or <code inline="">readlines()</code>.</p>
<h3><strong>Example: Reading the Entire File</strong></h3>
<pre><code class="language-python">with open("example.txt", "r") as file:
    content = file.read()
    print(content)
</code></pre>
<h3><strong>Example: Reading Line by Line</strong></h3>
<pre><code class="language-python">with open("example.txt", "r") as file:
    for line in file:
        print(line.strip())  # strip() removes extra spaces or newline characters
</code></pre>
<h3><strong>Example: Reading Specific Lines</strong></h3>
<pre><code class="language-python">with open("example.txt", "r") as file:
    first_line = file.readline()  # Reads one line
    all_lines = file.readlines()  # Reads all lines into a list
</code></pre>
<hr>
<h2><strong>4. Appending to a File</strong></h2>
<p>To add data without overwriting, use <code inline="">"a"</code> mode.</p>
<pre><code class="language-python">with open("example.txt", "a") as file:
    file.write("\nThis is a new line appended to the file.")
</code></pre>
<hr>
<h2><strong>5. Closing a File</strong></h2>
<p>It is important to close a file after operations to free system resources. Using <code inline="">with open()</code> automatically handles this.</p>
<pre><code class="language-python">file = open("example.txt", "r")
content = file.read()
file.close()  # Manually closing the file
</code></pre>
<p>However, using <code inline="">with open()</code> is the preferred approach since it automatically closes the file.</p>
<hr>
<h2><strong>6. File Existence Check</strong></h2>
<p>To avoid errors when opening a file, check if it exists using <code inline="">os.path.exists()</code>.</p>
<pre><code class="language-python">import os

if os.path.exists("example.txt"):
    with open("example.txt", "r") as file:
        print(file.read())
else:
    print("File does not exist.")
</code></pre>
<hr>
<h2><strong>7. Deleting a File</strong></h2>
<p>Use the <code inline="">os</code> module to remove a file.</p>
<pre><code class="language-python">import os

if os.path.exists("example.txt"):
    os.remove("example.txt")
    print("File deleted.")
else:
    print("File not found.")
</code></pre>
<hr>
<h2><strong>Conclusion</strong></h2>
<p>Python makes file handling simple with built-in functions for reading, writing, appending, and deleting files. Using <code inline="">with open()</code> ensures proper resource management. Understanding these basics is essential for working with file-based applications.</p>
<p>You can also make one involving structured data like JSON or CSV. </p></body></html>