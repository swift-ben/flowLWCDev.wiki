<h2>Flow Record Form (beta)</h2>
<p>A LWC leveraging lightning-record-edit-form and lightning-layout to expose record edit/create forms to visual flow. Admins can define what fields to display and users have the ability to add additional rows to create new records.</p>
<p>The instantiated/edited records are then passed back into the flow where they can be created or updated (the LWC itself does not create or update records).</p>
<h3>Configuration Instructions</h3>
<ol>
  <li>Install the unmanaged package in <a href="https://login.salesforce.com/packaging/installPackage.apexp?p0=04t8c000000yj0D">Production</a> or a <a href="https://test.salesforce.com/packaging/installPackage.apexp?p0=04t8c000000yj0D">Sandbox.</a></li>
  <li>Review the components in the provided Sample Flow
    <ul>
      <li>If you want to use the Sample Flow in Production, add some filters on Get Accounts and Get Contacts to avoid attempting to query all Records</li>
    </ul>
  </li>
  <li>To configure the LWC
    <ol>
      <li>Add a Screen Component to a Flow</li>
      <li>Drag the Flow Record Form LWC into the Screen</li>
      <li>Wait for the config to load (this may take a minute as the LWC loads all SObjects)</li>
      <li>Use Object Name to select the SObject to provide form(s) for</li>
      <li>Use Record Collection to select the collection of SObject Records from your Flow to edit/insert
        <ul>
          <li>To let users edit existing records and create new ones, use records from a Record Lookup Element</li>
          <li>To only let users create new records, use an empty collection variable</li>
        </ul>
      </li>
      <li>Click "Add/Edit Fields"</li>  
      <li>Use the provided UI to add fields to display in the form
        <ul>
          <li>Field: select the field</li>
          <li>Label: customize the label to display on the form</li>
          <li>Required: set the field to be required</li>
          <li>Input Size: define the input size for the field in a grid of 12 columns. See <a href="https://developer.salesforce.com/docs/component-library/bundle/lightning-layout-item/example" target="_blank">lightning-layout-item documentation for more info.</a></li>
        </ul>
</li>
      <li>In Advanced, select "Manually assign variables and define a Record Collection for the updated Records to return to your Flow
        <ul>
        <li><b>Important: the Record Collection SOBject Type must be the same as the input Record Collection (3.v) and Object Name (3.iv) or your Flow will fail</b></li> 
        <li>If you wish to save the changes made in memory and let users return the component to make additional changes, select the same SOBject Collection you used to input into the LWC</li>
        </ul>
</li>
      </li>
    </ol>
  </li>
</ol>
<h3>Coming Soon...</h3>
<ul>
  <li>Styling for required fields</li>
  <li>Tooltips in Custom Property Editor</li>
  <li>Option to hide "Add" button</li>
  <li>Improved error handling</li>
</ul>
<h3>Caveats</h3>
<ul>
  <li>For now, users only have the ability to remove rows of instantiated Records in the LWC, not to delete existing Records being edited</li>
  <li>Using lightning-record-edit-form means that this component is subject to Permissions and Sharing Settings</li>
  <li>lightning-record-edit-form supports most, but not all, SObjects. For example, Event and Task are not supported. Read more <a href="https://developer.salesforce.com/docs/component-library/bundle/lightning-record-edit-form/documentation">here</a> under "Supported Objects"</li>
  <li>Error handling is not thorough just yet so bugs in LWCs might not be handled gracefully. Test thoroughly before implementing in Prod</li>
</ul>