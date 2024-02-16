### Prerequisites:
1. Clone the [Azure Functions Python Worker](https://github.com/Azure/azure-functions-python-worker) to your local machine and checkout to the branch `hallvictoria/sdk-bindings`.
2. Clone the [Azure Functions Python Library](https://github.com/Azure/azure-functions-python-library) to your local machine and checkout to the branch `hallvictoria/sdk-bindings`.
3. Follow the steps listed in the [Debug Python Worker with Azure Functions Host Wiki](https://github.com/Azure/azure-functions-python-worker/wiki/Debug-Python-Worker-with-Azure-Functions-Host) to set up your local environment.
4. Install the test py-pi library: `pip install -i https://test.pypi.org/simple/ azure-functions-extension-blob`



### Set up the Function App
1. Set the `AzureWebJobsScriptRoot` variable in **launchSettings.json** to the directory of the function app you want to test.

`"AzureWebJobsScriptRoot": "...\\azure-functions-python-extensions\\azure-functions-extension-blob\\samples\\blob_samples_blobclient"`

2. Set the `AzureWebJobsStorage` variable in **launchSettings.json** to the connection string of the storage account you want to connect to.

`"AzureWebJobsStorage": "..."`

3. Set the `path` parameter of the Blob Trigger and Blob Input bindings in **function_app.py** to the path to your blob. 

`@app.blob_trigger(arg_name="client",
                path="test-input/test.txt",
                connection="AzureWebJobsStorage")`

`@app.blob_input(arg_name="client",
                path="test-input/test.txt",
                connection="AzureWebJobsStorage")`

4. Start the Functions Host process in Visual Studio.

5. Execute the function by uploading a blob to the storage account or sending an HTTP request to the endpoint provided.
 
