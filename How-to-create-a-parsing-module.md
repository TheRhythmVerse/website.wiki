# Language-specific information
## Python
A RhythmVerse module in Python has a few requirements. 
### Maximum version
Don't go over Python 3.9 unless you absolutely need a package that is only compatible with a higher version. Inform me if this is the case as soon as you find out you need this.
### Needs to be run via Flask
Because the RhythmVerse is largely built on PHP, Python modules will be access using Flask as a server and the corresponding end points. This is what such an end point looks like in the Flask script file:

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
When you include scripts, use os.path.abspath and os.path.join so that your module works under any path hierarchy. Your module will be grabbed and installed locally on RhythmVerse main server and it will be called from multiple paths

# Universal information
Your module needs to expose 2 main methods: validate and parse
