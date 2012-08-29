An API is provided for interfacing with the module server. This is designed to allow creation of interfaces to install, remove, review, and rate modules that are created.

The module_client object is the core part of the API:

  * **module_client()** : creates a module client object. The object will immediately start retrieving basic module info from the server. module_pump() should be called on it every frame. Has the following fields:
  is_complete: true iff the current operation is complete and a new operation can be started. When the module_client is first created it automatically starts an operation to get the summary of modules.
  downloaded_modules: a list of downloaded modules that are currently installed.
  module_info: info about the modules available on the server.
  error: contains an error string if the operation resulted in an error, null otherwise.
  kbytes_transferred: number of kbytes transferred in the current operation
  kbytes_total: total number of kbytes to transfer to complete the operation.
  * **module_pump(module_client)**: pumps module client events. Should be called every cycle.

To start interacting with the module server you should create and store a module_client object. When the module_client object is created it connects to the module server and gets a summary of available modules. You should call module_pump() every frame on the module_client object.

When module_client.is_complete is true, it means the client has retrieved a summary of available modules. You can query module_client.module_info to access an FSON document which has information about the modules available.

You can also query downloaded_modules to see the modules that have already been downloaded.

During a transfer you can also query kbytes_transferred and kbytes_total to get an idea of how far along the current operation is.

  * **module_install(module_client, string module_id)** : begins downloading the given module and installing it. This should only be called when module_client.is_complete = true (i.e. there is no operation currently underway)

This is used to begin the client downloading and installing the given module. This begins a new operation and so is_complete will now be false until the module is successfully installed.

  * **module_uninstall(string module_id)** : uninstalls the given module

  * **module_rate(module_client, string module_id, int num_stars (1-5), (optional) string review)** : begins a request to rate the given module with the given number of stars, optionally with a review.

This is used to begin an operation to rate the given module. A review may also be given. This begins a new operation and so is_complete will be false until the rating has been sent.

  * **module_launch(string module_id)** : launch the game using the given module.

This will relaunch the game using the given module.

## Example

Suppose you want to try this all out using the debug console. Fire up the game and ctrl+d, then:

    --> set(vars.client, module_client())  // create my module client
    --> vars.client.is_complete
    0
    --> module_pump(vars.client)
    --> module_pump(vars.client)
    --> module_pump(vars.client)
    --> module_pump(vars.client)
    --> module_pump(vars.client) // pump several times to give time to connect to the server
    --> vars.client.is_complete
    1
    --> vars.client.module_info
    {
    	"duxduo": {
    		"description": "Scrolling 2D shooter meets RTS.",
    		"name": "Dux Duo",
    		"previous_versions": [],
    		"version": [0,2]
    	}
    }
    --> module_install(vars.client, 'duxduo')  // install duxduo
    --> vars.client.is_complete
    0
    --> module_pump(vars.client)
    --> module_pump(vars.client)
    --> module_pump(vars.client)
    --> module_pump(vars.client) //number of pumps needed will vary
    --> vars.client.is_complete
    1
    --> vars.client.error //will be null if all was okay
    null
    --> module_launch('duxduo') //let's play duxduo!