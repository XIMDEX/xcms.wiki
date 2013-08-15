# Schema example

**RNG schemas** in Ximdex brings you the possibility of define your documents in a proper way and syntactically correct. All your RNG schemas will be stored in a _single folder_ under your project root node called **schemas**.

Thanks to this, every new document will be well-formed and using the Ximdex CMS's XML editor, Xedit, you will be able to keep checking if your edited documents are still satificying our defined schemas. With a single click, you can validate your documents and check your syntax errors on the fly.

The common and easy example used to undestand how the schemas work together with your XML documents is an **addressbook**.

Imagin that you represent your contact list in a XML doc like this:

`<addressBook>

	<card>
		<name>John Doe</name>
		<email>jdoe@example.net</email>
		<note>Nobody knows</note>
	</card>
</addressBook>`




[Click here](https://github.com/XIMDEX/ximdex/blob/master/modules/ximLOADER/projects/AddressBook/Local_server/ximdoc/ab-01.xml) to see the full XML example.

[Click here](https://github.com/XIMDEX/ximdex/blob/master/modules/ximLOADER/projects/AddressBook/ximpvd/rng-addressbook.xml) to see the whole schema code.

# Transformation template example