To authenticate to the API  you need to provide api.key and api.origin to the file local.properties. Those informations are available on the Rubeus platform.

After that, to make use of the API with Retrofit, you need to register the endpoint that you're going to use in an Java Interface. For this reason the RubeusEndpointsAPI interface was created and, at the moment, contains only the declaration of a method to fetch contact informations. 

The following endpoints will be useful for further implementations, such as advance in the process of solicitation.

- To fetch all the registered events: {{base_url_rubeus}}/api/Evento/listarTipoEvento?origem=7&token={{token_rubeus}}.
- To fetch the steps of a process: {{base_url_rubeus}}/api/Processo/listarEtapas?origem=7&token={{token_rubeus}}&id=3. The id=3 identifies the process.
- To create an event at Rubeus platform: {{base_url_rubeus}}/api/Evento/cadastro?origem=7&token={{token_rubeus}}. It's expected that you provide the type of event (by its id) and an object of type person with the id of the contact related to the register that you intent to create. 
Example:
![image](https://github.com/user-attachments/assets/c87330fa-b61a-4b64-9cdd-0d02d58df82f)
