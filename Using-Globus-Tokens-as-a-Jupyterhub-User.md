The following is an example for how to start transfers as a *user* after logging into Jupyterhub. It assumes the admin has already setup Jupyterhub correctly, and that the user has started up a python Notebook.

First off, a user logs into Jupyterhub. Once they start up a Python Notebook, they need to get their tokens:

    import pickle, base64, os
    data = pickle.loads(base64.b64decode(os.getenv('GLOBUS_DATA')))

`data` will look like:

    {
        'client_id': '4efe3069-e748-4b4d-8c5f-fbe515dc5e42', 
        'tokens': {
            'transfer.api.globus.org': {
                'refresh_token': <RefreshToken>, 
                'access_token': <AccessToken>,
                <More Stuff>
            },
            ...<More Tokens here>...
        }
    }

For most purposes, only the access token will be needed, and the result looks like this:

    import globus_sdk
    transfer_authorizer = globus_sdk.AccessTokenAuthorizer(data['tokens']['transfer.api.globus.org']['access_token'])
    tc = globus_sdk.TransferClient(authorizer=transfer_authorizer)

`tc` should be everything required for transfer. After running the snippet below, it should display a list of recently used endpoints:

    tc = globus_sdk.TransferClient(...)
    endpoint = tc.get_endpoint(endpoint_id)
    print("Endpoint name:",
        endpoint["display_name"] or endpoint["canonical_name"])

If the user wants to do a long running task, and they really want to use Refresh Tokens, they need a better Authorizer. We need a better class capable of doing the 'refreshing'. The users code then looks like this:

    client = globus_sdk.NativeAppAuthClient(data['client_id'])
    transfer = data['tokens']['transfer.api.globus.org']

    authorizer = globus_sdk.RefreshTokenAuthorizer(transfer['refresh_token'], client, access_token=transfer['access_token'], expires_at=transfer['expires_at_seconds'])
    tc = globus_sdk.TransferClient(authorizer=authorizer)

Everything else is the same as before, but now the user can use `tc` until the end of time.