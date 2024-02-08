# General information
The RhythmVerse is built so that we can plug in modules to parse game file any kind of game format. If you already have a script that extracts information from a file or if you want to create one, these are the simple requirements for your module to be integrated in the Rhythmverse

# Language-specific information
## Python

### Maximum version
Don't go over Python 3.9 unless you absolutely need a package that is only compatible with a higher version. Inform me if this is the case as soon as you find out you need this.
### Needs to be run via Flask
Because the RhythmVerse is largely built on PHP, Python modules will be accessed using Flask as a server and the corresponding end points. This is what such an end point looks like in the Flask script file:

`@app.route('/parse/config/wtde', methods = ['GET', 'POST'])`  
`def parse_config_wtde():`  
    `"""`  
    `Sample return`  
    `{`  
        `"data": {`  
            `"ModInfo": {`  
                `"author": "AddyMills",`  
                `"description": "Created with Addy's Toolkit",`  
                `"name": "dlc1812682746",`  
                `"version": "1"`  
            `},`  
            `"SongInfo": {`  
                `"artist": "Billy Talent",`  
                `...`  
                `"whammycutoff":"0.45"`  
            `}`  
        `},`  
        `"status": "success",`  
        `"statusCode": 200`  
    `} `  
    `"""`  
    `error = False`  
      
    `if request.method == 'GET':`  
        `get_data = parse_multi_form(request.args)`    
        `package_path = get_data.get('package_path')`    
    `else:`    
        `post_data = parse_multi_form(request.values)`    
        `package_path = post_data.get('package_path')`    
    
    `if package_path is None:`    
        `error = True`    
        `error_message = "Missing package path"`    
    
    `if error is True:`    
        `return jsonify(status= "error", message= error_message, statusCode= 200), 200`    
    
    **`parse_data = WTDE.rv_output(package_path)`**    
    `if(parse_data is False or parse_data is None):`    
        `return jsonify(status= "error", message= "Invalid status returned", statusCode= 200), 200`    
    
    `return jsonify(status= "success", data= parse_data["ini"], statusCode= 200), 200`    

In bold you can see the line where the function (`rv_output` in this case) from the module (`WTDE` in this case) will be called.

This is how the module will be loaded:

`# Construct the absolute path to the toolkit directory`  
`wtde_directory = os.path.abspath(os.path.join(script_dir, "../vendor_custom/Addys-Guitar-Hero-Toolkit"))`  
`try:`  
    `# Now import the module`  
    `import toolkit_functions as WTDE`  
`except ImportError as e:`  
    `logging.error(f"Error importing toolkit_functions: {e}")`  
    `raise  # Raise the ImportError to indicate the failure`  

Your module can employ a class structure or not, it doesn't matter

### Needs to be environment-agnostic
When you include scripts, use `os.path.abspath` and `os.path.join` so that your module works under any path hierarchy. Your module will be grabbed and installed locally on RhythmVerse main server and it will be called from multiple different paths.

# Universal information
Your module will be fed a full path to a local file (or files if more than one is involved in the parsing process). With that...
## File formats
Make sure your module can load any format the game supports. If the game supports loading .zip and .7z, your module should support both. If it doesn't, please let me know
## Methods to expose
Your module needs to expose 3 main methods: validate, parse and extract.
### Validate
This method takes care of telling whether the file your module is handling is actually a valid file for the format you're handling. This method doesn't need to actually parse the file unless parsing is essential to validating. 

This is an example of the expected response in case the file can't be validated:
`{"status":"error","message":"Invalid INI file"}`

This is an example of the expected response in case the file is valid:
`{"status":"success","message":"ok"} //message is present only for parity`

### Parse
This method takes care of extracting information from the file. The response format should follow a simple structure that divides information between `ini` and `content`. `ini` represents the text, plain text, JSON string, etc. file that tells the game things like the title of the song, length, creator, etc. `content` is the game file itself in binary form, usually a .mid file but not always. Because the ini and the content files can have different structures, there is no set format, that's entirely up to your code and the specifics of the format you're handling. Just make sure to:
1. Pass all availabe information, it will be the RhythmVerse's parser library job to filter out what not needed
2. Pass the `ini` section of the response package in a dictionary format
3. Communicate the structure you use so that the parser library can be properly coded on our part

### Extract
This method takes care of extracting game files from the container. This is very straightforward and the module simply needs to return the requested file.