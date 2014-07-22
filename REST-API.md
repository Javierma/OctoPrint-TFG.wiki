# REST API

----

**Note:** The REST API as available in OctoPrint's `devel` branch is light years ahead of this basic API and replaces it **completely** -- you can find its documentation at [docs.octoprint.org](http://docs.octoprint.org).

----

Work is being done on providing a REST API for remotely manipulating OctoPrint (e.g. from shell scripts, browser extensions, ...). Currently the API only offers to upload a GCODE file to OctoPrint and optionally directly printing it and querying the current printer state.

## Basics

In order to be able to use the API, it needs to be enabled in the configuration (`api > enabled` set to `True`) and the proper API key needs to be supplied on each request as parameter `apikey`.

## Uploading and printing

  * Endpoint: `http://<baseurl>/api/load`
  * Method: `POST`
  * Content-Type: `multipart/form-data`
  * Parameters:
    * `file` (obligatory): File contents + name to upload (base64 encoded as part of the multipart request)
    * `print` (optional): If supplied and set to true, the file will directly be printed after upload

## Query printer state

  * Endpoint: `http://<baseurl>/api/state`
  * Method: `GET`


## Examples
  * Enable the API in Settings.  Then simply access this URL, replacing putting your API key in the right place:  
  * http://localhost:5000/api/state?apikey=PUT_YOUR_API_KEY_HERE

