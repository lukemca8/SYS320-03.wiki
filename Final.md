# IOC Pattern Matching Script

![image](https://github.com/user-attachments/assets/f1fc2ddb-8a92-4f9a-a7ef-39406b8eb1d2)

The IOC Pattern Matching Script is a Bash script that automates the process of fetching the content of a web page, extracting specific patterns from an HTML table, and saving the matching patterns to a file.

## Script Breakdown

1. **Indicators Array**:
   - The script starts by defining an array called `indicators` that contains a list of patterns to match against the extracted patterns from the HTML table.
   - These indicators can be modified to include any desired patterns that need to be matched.

2. **Output File**:
   - The script prompts the user to provide a name for the output file using the `read` command and stores it in the `output_file` variable.
   - If the specified output file doesn't exist, the script creates it using the `touch` command.

3. **Fetching Web Page Content**:
   - The script uses the `curl` command to fetch the content of the web page located at `http://10.0.17.6/IOC.html`.
   - The `-s` flag is used to perform the request silently without displaying progress or error messages.

4. **Extracting Patterns from HTML Table**:
   - The fetched web page content is piped to the `xmlstarlet` command, which is a command-line tool for processing XML and HTML documents.
   - The `sel` command is used to select specific elements from the HTML document.
   - The `-t` flag specifies that we want to transform the XML document.
   - The `-v` flag is used to extract the text content of the selected elements.
   - The XPath expression `//tr/td[1]` selects the first `<td>` element from each `<tr>` (table row) in the HTML table.
   - The extracted patterns are stored in the `patterns` variable.

![image](https://github.com/user-attachments/assets/a7172dda-8f0a-456d-aee8-8d38ae32f4a1)

5. **Matching Patterns**:
   - The script reads each pattern from the `patterns` variable using a `while` loop and the `read` command.
   - For each pattern, the script iterates over the `indicators` array using a nested `for` loop.
   - If a match is found between the pattern and an indicator, the script uses the `echo` command to append the pattern to the specified `output_file`.

6. **Saving Matching Patterns**:
   - After processing all the patterns, the script prints a message indicating that the matching patterns have been saved to the specified `output_file`.

## Script Execution
![image](https://github.com/user-attachments/assets/d48bb176-62f5-4bef-b3e6-8638ce6bf308)