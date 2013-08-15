# Schema example

**RNG schemas** in Ximdex brings you the possibility of define your documents in a proper way and syntactically correct. All your RNG schemas will be stored in a _single folder_ under your project root node called **schemas**.

Thanks to this, every new document will be well-formed and using the Ximdex CMS's XML editor, Xedit, you will be able to keep checking if your edited documents are still satificying our defined schemas. With a single click, you can validate your documents and check your syntax errors on the fly.

The common and easy example used to undestand how the schemas work together with your XML documents is an **addressbook**.

Imagine that you represent your contacts list in a XML doc like this:

`
 <addressBook>
	<card>
		<name>John Doe</name>
		<email>jdoe@example.net</email>
		<note>Nobody knows</note>
	</card>
 <addressBook>
`

This is a simple way to define a contact in your addressbook, with a _name_, an _email _and a _note_.

The RNG schema associated to this document would be:

`<?xml version="1.0" encoding="UTF-8" ?>
<grammar xmlns="http://relaxng.org/ns/structure/1.0" xmlns:xim="http://ximdex.com/schema/1.0">
 	<start>
 		<element name ="docxap">
 			<ref name="addressBook.class"/>
 		</element>
 	</start>
 	<define name="addressBook.class">
 		<element name="addressBook">
 			<zeroOrMore>
 				<ref name="card.class"/>
 			</zeroOrMore>
 		</element>
 	</define>
 	<define name="card.class">
 		<element name="card">
                	<attribute name="id_image" xim:type="imageSelector" /> 
 			<ref name="name.class"/>
 			<ref name="email.class"/>
 			<optional>
 				<ref name="note.class"/>
 			</optional>
 		</element>
                
 	</define>
 	<define name="name.class">
 		<element name="name">
 			<text/>
 			<xim:default_content>[name]</xim:default_content>
 		</element>
 	</define>
 	<define name="email.class">
 		<element name="email">
 			<text/>
 			<xim:default_content>[email]</xim:default_content>
 		</element>
 	</define>
 	<define name="note.class">
 		<element name="note">
 			<text/>
 			<xim:default_content>[note]</xim:default_content>
 		</element>
 	</define>
</grammar>`

[Click here](https://github.com/XIMDEX/ximdex/blob/master/modules/ximLOADER/projects/AddressBook/Local_server/ximdoc/ab-01.xml) to see the full XML example.

[Click here](https://github.com/XIMDEX/ximdex/blob/master/modules/ximLOADER/projects/AddressBook/ximpvd/rng-addressbook.xml) to see the whole schema code.

# Transformation template example