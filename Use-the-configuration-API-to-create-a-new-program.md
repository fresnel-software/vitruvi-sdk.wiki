# Obtaining the program configuration
From the program sidebar (admin->network operator->programs)

<img width="404" alt="image" src="https://github.com/fresnel-software/vitruvi-sdk/assets/24325587/e421f965-8c84-4979-862d-25b286ea0f8f">


you can download the configuration file (json)

# Uploading the file using the API (next version will have the UI to do it)

`curl --location '<url>/api/v1/configuration_library/import_program?network_operator=<network_operator_id>' \
--header 'Authorization: JWT <token>' \
--form 'file=@"<path_to_file>"'`