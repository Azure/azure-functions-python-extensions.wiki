### Function execution times out without any error

There is a known issue where functions that have an invalid connection string will time out during execution without any errors being thrown. If you're experiencing this issue, please confirm that your connection string setting is valid and refer to the following example.



In this example, the connection string setting is `MyConnectionString`:
```
@app.blob_trigger(arg_name="client", path="PATH/TO/BLOB", connection="MyConnectionString")
def blob_trigger(client: blob.BlobClient):
```

`MyConnectionString` must also be a defined App Setting with a valid connection string.

<img width="412" alt="image" src="https://github.com/Azure/azure-functions-python-extensions/assets/59299039/d7243f76-3094-4d74-bd8a-df155bf5e599">


If you are executing the function locally, `MyConnectionString` must be set in your `local.settings.json` file. 
```
{
  "IsEncrypted": false,
  "Values": {
    "AzureWebJobsStorage": "",
    "FUNCTIONS_WORKER_RUNTIME": "python",
    "AzureWebJobsFeatureFlags": "EnableWorkerIndexing",
    "PYTHON_ISOLATE_WORKER_DEPENDENCIES": "1",
    "MyConnectionString": "<your connection string>"
  }
}
```

Please note: support for sdk type bindings is not yet supported in the latest Core Tools version (4.0.57)

***
### Azure Functions Python Worker Known Issues:
Please refer to the Issues and / or Wiki for the [Azure Functions Python Worker](https://github.com/Azure/azure-functions-python-worker)

### Azure Storage Blobs Known Issues:
Please refer to the Issues and / or Wiki for the [Azure SDK for Python](https://github.com/Azure/azure-sdk-for-python)