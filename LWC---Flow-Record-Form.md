<h2>Flow Record Form</h2>
<p>A LWC leveraging lightning-record-edit-form and lightning-layout to expose record edit/create forms to visual flow. Admins can define what fields to display and users have the ability to add additional rows to create new records or flag existing records for deletion. Admins can choose whether or not to allow users to add new rows or to delete existing records.</p>
<p>The instantiated/edited/deleted records are then passed back into the flow where they can be created, updated or deleted (the LWC itself does not create, update or delete records).</p>
<p><a href="https://youtu.be/5271O2nTJpA" target="_blank">Demo here</a></p>
<p>This is a work in progress, so please let me know if you run across any bugs or have ideas for improvement by logging an <a href="https://github.com/swift-ben/flowLWCDev/issues" target="_blank">issue.</a></p>
<h3>Configuration Instructions</h3>
<ol>
	<li>Install the unmanaged package in <a href="https://login.salesforce.com/packaging/installPackage.apexp?p0=04t8c000000z4iX">Production</a> or a <a href="https://test.salesforce.com/packaging/installPackage.apexp?p0=04t8c000000z4iX">Sandbox.</a></li>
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
                        <li>Hide the screen footer</li>
			<li>Use "Record Collection" to select the collection of SObject Records from your flow to edit/insert
				<ul>
					<li>To let users edit existing records and create new ones, use records from a Record Lookup Element</li>
					<li>To only let users create new records, use an empty collection variable</li>			
				</ul>
			</li>
			<li>To prevent users from adding new records, check "Hide Add Button"</li>
			<li>To allow users to mark existing records for deletion, check "Allow Delete"
				<ul>
					<li>The LWC doesn't actually delete records. To delete the records
						<ul>
							<li>Set a record collection variable in the "Records to Delete" output under Advanced. <b>Important: this collection must hold the same SObject as the "Record Collection" input variable</b></li>
							<li>Delete the output record collection variable in the flow</li>
							<li><i>See the Contact path in the Sample Flow for an example of deleting records</i></li>
						</ul>
					</li>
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
			<li>In Advanced, Select "Manually assign variables" and: 
				<ul>
					<li>Use "The Records" to define a record collection for the updated records to return to your Flow
						<ul>
							<li><b>Important: the record collection SOBject Type must be the same as the input "Record Collection" (3.iv) or your flow will fail</b></li> 
							<li>If you wish to save the changes made in memory and let users return the component to make additional changes, select the same SOBject Collection you used to input into the LWC</li>
						</ul>
					</li>
					<li>If deleting records, use "Records to Delete" to define a record collection to delete 
						<ul>
							<li><b>Important: the record collection SOBject Type must be the same as the input "Record Collection" (3.iv) or your flow will fail</b></li> 
							<li>Allowing users to select records to delete requires checking "Allow Delete" in the inputs</li>
							<li>The LWC doesn't delete the records. You'll need to delete them in the flow (see the Contacts path in the Sample Flow)</li>
						</ul>
					</li>
				</ul>	
			</li>
		</ol>
	</li>
	<li>If you are expecting users to edit existing records and add new ones, you'll need to assign those records to different collections for insert/upsert (based on whether or not they already have an Id) in the flow after the component. See the Contacts or Accounts paths in the Sample Flow for examples.</li>
</ol>

<h3>Caveats</h3>
<ul>
	<li>Using lightning-record-edit-form means that this component is subject to Permissions and Sharing Settings</li>
	<li>lightning-record-edit-form supports most, but not all, SObjects. For example, Event and Task are not supported. Read more <a href="https://developer.salesforce.com/docs/component-library/bundle/lightning-record-edit-form/documentation">here</a> under "Supported Objects"</li>
</ul>