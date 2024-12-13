# Web-Fetched IOC Pattern Matching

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

# Access-Log IOC Pattern Matching

![image](https://github.com/user-attachments/assets/41a7063e-c865-487d-8c4d-276dbbb01d2b)


The IOC Pattern Matching Script is a Bash script that processes an Apache access log file, checks for indicators of compromise (IOCs) based on a provided IOC file, and generates a report of the matching log entries.

## Script Breakdown

1. **Command-line Arguments**:
   - The script expects two command-line arguments: the path to the access log file (`log_file`) and the path to the IOC file (`ioc_file`).
   - These arguments should be provided when executing the script.

2. **Output File**:
   - The script defines the name of the output file as `report.txt`.
   - If the output file already exists, it will be overwritten with the new report.

3. **Creating the Output File**:
   - The script uses the `echo` command to create or overwrite the output file with the header row "IP, Date/Time, Page".
   - The `>` redirection operator is used to redirect the output of `echo` to the output file.

4. **Reading IOCs from the IOC File**:
   - The script reads the indicators of compromise from the IOC file using the `grep` command.
   - The `grep -v '^#'` command excludes any lines starting with `#` (comments) from the IOC file.
   - The IOCs are stored in the `indicators` array.

![image](https://github.com/user-attachments/assets/6a406840-84e5-44e4-9edf-3eeb3cad2923)


5. **Processing the Log File**:
   - The script starts a `while` loop that reads each line of the log file using `read -r line`.
   - The `<` redirection operator is used to read the log file line by line.

6. **Extracting Log Entry Fields**:
   - Inside the loop, the script extracts the IP address, date/time, and page accessed from the current log line using `awk` and `sed` commands.
   - The IP address is extracted using `awk '{print $1}'`.
   - The date/time is extracted using `awk '{print $4 " " $5}'` and `sed 's/\[//;s/\]//'` to remove the square brackets.
   - The page accessed is extracted using `awk '{print $7}'`.

![image](https://github.com/user-attachments/assets/c7bbca94-9295-4aa5-867c-d6e25b43310b)


7. **Checking for IOC Matches**:
   - The script iterates over each indicator in the `indicators` array using a `for` loop.
   - For each indicator, the script uses `grep` with the `-q` option to check if the current line contains the indicator. The `-q` option suppresses the output.
   - If a match is found, the script appends the IP address, date/time, and page accessed to the output file using `echo` and the `>>` redirection operator.
   - The `break` statement is used to exit the inner loop and move to the next log line, avoiding duplicate matches.

8. **Saving the Report**:
   - After processing all the lines in the log file, the script prints a message indicating that the report has been saved to the specified output file.

## Script Execution

![image](https://github.com/user-attachments/assets/f1a8104c-81b6-49c7-9630-810d14062efe)

# Automated HTML IOC Report

![Screenshot_49](https://github.com/user-attachments/assets/a70bf616-2942-42fe-86ba-e95eb7c2e7ac)

This Bash script generates an HTML report from a text file containing access logs with IOC indicators. The script reads the input file, extracts the relevant information, and creates an HTML file with a table displaying the access logs.

## Script Breakdown

### Input and Output Files
- The script defines two variables:
  - `input_file`: The name of the input file containing the access logs (default: "report.txt").

![Screenshot_50](https://github.com/user-attachments/assets/cfa125f9-e26e-4572-a8e9-b203b96de138)

  - `output_file`: The name of the output HTML file (default: "report.html").

![Screenshot_51](https://github.com/user-attachments/assets/d655d435-3c37-483a-9db1-bfded2b21a1f)

### HTML Template
- The script defines an HTML template using a multi-line string called `html_template`.
- The template includes the basic structure of an HTML document, including the `<!DOCTYPE html>` declaration, `<html>`, `<head>`, and `<body>` tags.
- The `<head>` section contains the document title and CSS styles for the table.
- The `<body>` section includes a heading and a table with placeholder rows (`<!-- TABLE_ROWS -->`).

### Table Styling
- The CSS styles for the table are defined within the `<style>` tags in the HTML template.
- The styles include:
  - `border-collapse: collapse;`: Collapses the table borders into a single border.
  - `width: 100%;`: Sets the table width to 100% of its container.
  - `th, td { ... }`: Defines styles for table header and data cells, including padding, text alignment, and bottom border.
  - `th { ... }`: Sets a background color for the table header cells.

### Generating Table Rows
- The script uses a `while` loop to read each line of the input file.
- The `IFS=", "` sets the field separator to a comma followed by a space, allowing the script to split each line into the `ip`, `datetime`, and `page` variables.
- Inside the loop, the script generates an HTML table row (`<tr>`) for each line of the input file.
- The table row contains table data cells (`<td>`) enclosing the values of `ip`, `datetime`, and `page`.
- The generated table rows are appended to the `table_rows` variable.

### Creating the HTML Report
- The script uses parameter expansion to replace the `<!-- TABLE_ROWS -->` placeholder in the HTML template with the actual table rows stored in the `table_rows` variable.
- The resulting HTML report is stored in the `html_report` variable.

### Saving and Moving the HTML Report
- The script saves the HTML report to the output file specified by `output_file` using the `echo` command and the `>` redirection operator.
- Finally, the script moves the HTML report to the `/var/www/html/` directory using the `mv` command.

## Usage
The script will generate an HTML report named `report.html` and move it to the `/var/www/html/` directory. Access the HTML report by navigating to `http://localhost/report.html` in a web browser.

## Script Execution
![Screenshot_48](https://github.com/user-attachments/assets/3f34d64c-0d32-4919-9b32-615d427a9a7f)

![Screenshot_47](https://github.com/user-attachments/assets/4b6c22b3-ebe4-4baf-aef8-00a86bc61e3a)