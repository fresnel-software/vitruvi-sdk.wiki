# Obtaining the program configuration
From the program sidebar (admin->network operator->program)
![image](https://github.com/fresnel-software/vitruvi-sdk/assets/24325587/7d3ba989-e66c-44a2-bf54-ffe89356c4a1)

you can download the configuration file (json)

# Uploading the file using the API (next version will have the UI to do it)

`curl --location '<url>/api/v1/configuration_library/import_program?network_operator=<network_operator_id>' \
--header 'Authorization: JWT <token>' \
--form 'file=@"<path_to_file>"'`