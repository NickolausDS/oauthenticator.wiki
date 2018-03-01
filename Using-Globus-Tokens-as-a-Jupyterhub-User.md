The following is an example for how to start transfers as a *user* after logging into Jupyterhub. It assumes the admin has already setup Jupyterhub correctly by [enabling auth_state](http://jupyterhub.readthedocs.io/en/latest/reference/authenticators.html#authentication-state), and that the user has started up a python Notebook.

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

    endpoint = tc.get_endpoint(endpoint_id)
    print("Endpoint name:",
        endpoint["display_name"] or endpoint["canonical_name"])
