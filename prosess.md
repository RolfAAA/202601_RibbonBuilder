**Prosess for å endre Ribbons i arbeidsbøker**

1. Download and install the Custom UI Editor.
2. Create or open the Excel file that you want to modify.
3. Write the VBA macro that you want to connect to the ribbon.
4. Save the Excel file.
5. Open the Custom UI Editor and select "File" > "Open" to open the Excel file.
6. From the "Insert" menu, select "Custom UI Part". This will insert an XML file into the workbook that will be used to define the customizations you want to make to the ribbon.
7. In the XML file, write the following code to create a button on the ribbon:

```xml
<customUI xmlns="http://schemas.microsoft.com/office/2006/01/customui">
  <ribbon>
    <tabs>
      <tab id="customTab" label="Custom Tab">
        <group id="customGroup" label="Custom Group">
          <button id="runMacroButton" label="Run Macro" onAction="runMacro" />
        </group>
      </tab>
    </tabs>
  </ribbon>
</customUI>
```
8. Replace "runMacro" in the **`onAction`** attribute with the name of your VBA macro.
9. Save the XML file and close the Custom UI Editor.
10. You can now run the macro by clicking the "Run Macro" button on the custom tab in the ribbon.

Note that the changes you make to the ribbon using the Custom UI Editor will only be visible in the Excel file that you modified. To share the customizations with other users, you will need to share the Excel file and have them make the same modifications in their own copy of the file.