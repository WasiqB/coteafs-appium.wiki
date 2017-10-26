Following is the server config list:

Key | Sample Value | Default Value | Description
----|--------------|---------------|------------
`ip` | 127.0.0.1 | null | IP Address
`port` | 4723 | 0 | Port Number
`start_up_time_out_seconds` | 60 | 60 | Wait timeout for Server to start.
`session_timeout` | 120 | 120 | New command timeout value.
`external` | true | false | true, if using external server run from terminal, else, if required for framework to start the server.
`appium_js_path` | path\to\appiumJS | null | Path to **main.js** file in appium installation directory.
`no_reset` | true | false | true, if app reset is not required, else, can be omitted.
`full_reset` | true | false | true, if full reset of app is required, else, can be omitted.