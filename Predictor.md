# jtag_utils.yaml

* The util_components section in the YAML based UVMF code generators can be used to characterize a 
  predictor with any combination of analysis ports and analysis exports. Once generated, the user only 
  needs to implement the behavioral model within the generated predictor class.
* The predictor to be used in our environment can optionally either be defined in the same YAML file as 
  the environment or in a separate file.  

![predictor_yaml](https://user-images.githubusercontent.com/113416660/208812143-78f40a50-786d-4002-8cb2-a01ee2ae20a2.png)  
```  
                            jtag_utils.yaml  
```  

`uvmf:`  
`  util_components:`  
`    jtag_predictor:`

* Tells UVMF code generator to create an analysis component with name ‘ALU_predictor’.  

`analysis_exports:`  
`- name: jtag_agent_b_ae`  
`  type: 'jtag_transaction #()'`  
`analysis_ports:`  
`- name: jtag_sb_ap`  
`  type: 'jtag_transaction #()'`  

* Tells UVMF code generator to create exports/ports with the specified names and specified transaction
  types.  

`type: predictor`  
* util_component type is predictor.  




