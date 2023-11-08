#### Reference weight as session metadata

To track and add reference weight for each mouse during water restriction, the code will look for a file named `mouse_reference_weight.xlsx` in the following location on the lab server: `M:\analysis\<FirstName>_<Surname>\mice_info`. 


The file is structured simply as follow:

![image](https://github.com/LSENS-BMI-EPFL/NWB_converter/assets/22441447/57c464be-9e2c-4fef-a675-c048457c7473)

**Notes**:
 - The code checks that the file exists, and that an entry for the mouse is in that table.
 - The code checks that this entry is convertible to a number.
 - For consecutive periods of water restriction which require tracking several reference weights, add as many columns as periods of water restriction: `reference_weight_1`, `reference_weight_2`, etc. **The matching of session date to period of water restriction is not implemented, and will raise an error.**


