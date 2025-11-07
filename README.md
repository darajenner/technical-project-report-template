# Dara's Technical Project Report Template

## Project Outline

This repository and associated project provide a minimalistic Microsoft Word document template, which can be used for write-up of reports on technical projects; especially those carried out in academic fields concerned with engineering and computing. It includes relevant styles for core elements of such reports and a set of pre-specified sections and chapters, as well as standard text and placeholders that are populated from proprties/metadata of documents based on the template. In addition, fields are provided, in the body of the documents based on the template, for the user to insert their company/institution logo and their signature.

## Downloading the Template

To obtain the template, its licence file, and this documentation, follow the steps below.

1. Browse to the project releases found at https://github.com/darajenner/technical-project-report-template/releases.
2. Find the release version that you would like to use.
3. From the *Assets* section under the release version of interest, follow the *Source code (zip)* or the *Source code (tar.gz)* link to download a compressed package of the release. In the example below, the *Source code (zip)* package was downloaded onto a machine running Windows 11.

    ![Downloaded Zip Package](./README-images/downloading-the-template-03.png)

4. Uncompress/extract the downloaded package to a folder of your choosing. In the example below, the built-in Windows extraction facility is used for this purpose, extracting the file into a sub-folder within the user's downloads folder.

    ![Extracting the Zip Package](./README-images/downloading-the-template-04.png)

5. Copy file `Dara's Technical Project Report Template.dotx`, from the extracted files, to a place where you might hold your custom templates, such as under folder `Custom Office Templates` under your `Documents` folder.

    ![Copying the Template File](./README-images/downloading-the-template-05.png)

Alternatively, if you wish to download only the template file itself, you can download the latest version of file `Dara's Technical Project Report Template.dotx` from the project repository itself and copy it to a folder where you might hold your custom templates.

## Creating a New Document Based on the Template and Initialising It

### Overview

The template includes relevant styles, sections, and headings that are common to most technical projects. Once a document based on the template is instantiated, it will inherit the style and layout of the template. This includes sections and top-level chapter headings, and incomplete text and sections that are automatically populated with the properties of a document and text using the relevant semantic styles of the template.

### Creating a New Document Based on the Template

To create a new document based on the template, ensure that you have Microsoft Word installed on your machine, then locate and double click the template file, `Dara's Technical Project Report Template.dotx`, which you downloaded and extracted as per instructions given under [Downloading the Template](#downloading-the-template). Rather than opening the template itself, this action should cause Word to open and create a new unnamed document based on the template.

In the screenshot below, a new document temporarily named *Document1* has been created.

![A new Document Based on the Template](./README-images/creating-a-new-document-based-on-the-template-01.png)

Note that, as shown in the screenshot above, Word may have created the document in read-only mode. If this is the case, before you can start editing the new document, you will have to let Word know that you wish to do so, by clicking the *Enable Editing* button shown in the notification.

![Enabling Editing on the New Document](./README-images/creating-a-new-document-based-on-the-template-02.png)

### Initialising the New Document's Properties

A number of elements in the template and, therefore, the new document depend on properties of the document embedded as metadata within the document. The majority of these need to be directly edited and initialised by you, before you begin editing the document. Others, such as the last saved date, will be automatically updated by Word and used by the document, as per the template design.

To initiate the new document's properties, follow the steps below.

1. Click *File* from Word's toolbar ribbon, then click *Info* from the options given on the left.

    ![Viewing Document Info](./README-images/initialising-the-new-documents-properties-01.png)

2. On the right, click the *Properties* option, then click *Advanced Properties* from the menu that appears.

    ![Launching Document Properties Editor](./README-images/initialising-the-new-documents-properties-02.png)

3. On the dialogue window that appears, select the *Summary* tab.

    ![Properties Editor Summary Tab](./README-images/initialising-the-new-documents-properties-03.png)

4. Edit values in the fields as noted below.

    - **Title**: Populate this with title-case title of your project. This should be succinct but informative. Further expansion of the title should be provided as a comment (see below). The text you provide here will be used on the cover page of the document, in the Declaration section of the document, and as headings for most of the document's pages.
    - **Subject**: Populate this with title-case context of your project. For example, this could be *MSc Computing Project for Academic Year 2025/2026*. The text you provide here will be used in the Declaration section of the document.
    - **Author**: Populate this with at least your first and last names. The text you provide here will be used on the cover page and in the Declaration section of the document.
    - **Manager**: Populate this with at least the first and last names of the project manager, line manager, or academic supervisor for whom you are delivering the project. In the case of an academic supervisor, ensure that you precede their name with their title abbreviation, such as *Dr* or *Prof*. The text you provide here will be used in the Declaration section of the document.
    - **Company**: Populate this with the name of the company or academic institution under or for whom the project is undertaken. In the case of an academic project, this would normally be the name of a university or college. The text you provide here will be on the cover page of the document.
    - **Category**: This property is not used by the template, but you can populate it with a term or keyword that describes the type of project, such as *Data Science* or *Electronics*.
    - **Keywords**: This property is not used by the template, but has been initialised with the word *Report*. You can populate it with more key words, separated by spaces, that could potentially be used for filtering the document in a document management system such as SharePoint.
    - **Comments**: Populate this with a description of the project, as a longer form of its title. The text you provide here will be used on the cover page of the document.
    - **Hyperlink base**: This property is not used by the template. However, if you will be uploading the document to an online file storage area (such as on SharePoint or a website), you can populate this field with the base URL of the directory from which the document will be accessed. You can populate this later, if you so wish, if you do not yet know what this URL will be.
    
    The following is an example of properties given for a fictitious project.
    
    ![Example Properties for a Report](./README-images/initialising-the-new-documents-properties-04.png)
    
5. Click *OK* to save the updated properties.

6. Back on the *Info* area, you should see some of the properties that you updated reflected under the *Properties* option. To see them all, and some that were not provided on the dialogue window but still need to be updated, click *Show All Properties*.

    ![Updated Properties for the Report](./README-images/initialising-the-new-documents-properties-06.png)
    
7. Update the **Status** property to text that represents the status of the document. As the document is new, a description such as *Draft* may be apt. The text you provide here will be used on the cover page of the document. Remember that you need to update this as your work on your report progresses. Once completed and before you submit your report, you should set this property to text such as *Final*.

    ![Updated Status Property](./README-images/initialising-the-new-documents-properties-07.png)

8. Click the back button in the top left of the program window to return to the document's contents.

    ![Returning to the Document Contents](./README-images/initialising-the-new-documents-properties-08a.png)
    
    > If you are using the latest version of Word, you should see the property changes you made automatically reflected on the cover page and the Declaration section. In older versions of Word, you may need to force a refresh of fields bound to the properties. Rather than doing this one-by-one, you can select the whole document, by using the `Ctrl+A` keyboard key combination, then pressing `F9`. If you are shown one or more dialogue windows about updating a table, in each case, select the *Update entire table* option, then click *OK*.
    >
    >![Update Table Dialogue Window](./README-images/initialising-the-new-documents-properties-08b.png)

9. Note that a field on the cover page of the report is likely to display *XXX 0000*. This field is expected to display the month and year of the last time that the document was saved. As the document has not yet been saved, this information cannot be displayed. So, save the document to a location of your choosing to allow for this information to become available to the document.

    > Note that, by default, Word should suggest the title of the document, as found in its *Title* property for its filename. If this does not happen, rather than typing this yourself, if you cancel the save dialogue and attempt to save the file a second time, the title is usually picked up on the second attempt.
    
10. Even after saving the file, with the file remaining open, you may still see the field on the cover page display *XXX 0000*. Rather than closing and opening the now-saved file, which will correct this field's value, you can right click on *XXX 0000*, then select *Update Field* from the popup menu, as shown below.

    ![Refreshing the Last Saved Month and Year Field](./README-images/initialising-the-new-documents-properties-09.png)

### Adding a Logo

On the top left of the cover page of the report, a field is provided for you to insert a logo, such as the logo of the company or institution for whom the report is being written or your project or product logo. If you do not wish to insert such a logo, you can delete this field. Otherwise, follow the steps below to insert the relevant logo.

1. Click the icon shown in the field.

    ![Invoking the Field for the Logo](./README-images/adding-a-logo-01.png)
    
2. Select the relevant option from the dialogue window that appears and carry out the relevant follow-on steps to locate, select, and load the logo image.

    ![Selecting the Relevant Option for Loading the Logo](./README-images/adding-a-logo-02a.png)
    
    > Note that you may need to resize and reshape the loaded image, as necessary, to ensure that it appears correctly, after it is loaded.
    
    In the example below, the logo of Birkbeck, University of London is inserted, as the *Company* property of the example document was set to `Birkbeck, University of London` earlier (in step 4 under [Initialising the New Document's Properties](#initialising-the-new-documents-properties))
    
    ![Logo Inserted](./README-images/adding-a-logo-02b.png)
    
### Adding Your Signature to the Declaration

On the second page of the document is a Declaration section, with a templated declaration that is automatically completed with the relevant properties of the document. You should check that this text reads well and, if you wish, upload an image of your hand-written signature in the image field included under **Signature:**. If you prefer, you can instead delete the field and type your full name, depending on what your organisation requires from you. Follow the steps below to insert the image of your signature.

1. Click the icon shown in the field.

    ![Invoking the Field for the Signature](./README-images/adding-your-signature-to-the-declaration-01.png)
    
2. Select the relevant option from the dialogue window that appears and carry out the relevant follow-on steps to locate, select, and load the signature image.

    ![Selecting the Relevant Option for Loading the Signature](./README-images/adding-your-signature-to-the-declaration-02a.png)
    
    > Note that you may need to resize and reshape the loaded image, as necessary, to ensure that it appears correctly, after it is loaded.
    
    In the example below, the signature of *Joe Bloggs* is inserted, as the *Author* property of the example document was set to `Joe Bloggs` earlier (in step 4 under [Initialising the New Document's Properties](#initialising-the-new-documents-properties))
    
    ![Signature Inserted](./README-images/adding-your-signature-to-the-declaration-02b.png)

## A Tour of the Template

### Overview

The document you have initialised includes all of the initial styles, sections, headings, and other parameters given in the template. The following is an outline of these and how they are intended to be used.

### Section and Page Breaks

The template breaks documents based on it into separate sections and provides page breaks between chapters. These breaks are not visible to you by default, but you need to be aware of their presence to ensure that you do not accidentally delete them or move them. To make the location of these and other invisible markup, such as beginning and ends of paragraphs, visible as annotations toggle on the option from the *Paragraph* section of the *Home* toolbar ribbon, as highlighted below.

![Section and Page Breaks Toggle Option](./README-images/section-and-page-breaks-01.png)

With these invisible markups shown as annotations, you will be able to identify their positions, as shown in the example below.

![Section and Page Breaks Annotated](./README-images/section-and-page-breaks-02.png)

### Styles

#### Overview

The template has a set of consistently defined styles that should be used by you, throughout your writing activities, to ensure that the structure and formatting of contents in the document are stored in the document in a semantic way, allowing Word to automatically:

- Derive the high-level structure of your document from heading styles used,
- Provide quick navigation to sections,
- Update and populate the embedded [Contents](#contents),
- Update and populate the embedded listings under [Figures, Tables, and Equations](#figures-tables-and-equations),
- Track references inserted into the body of the document and update and populate the embedded listing under [References](#references).

A [Style Previews](#style-previews) chapter is provided at the end of the template to demonstrate the look and feel of each style that you are expected or are likely to use. You can use this for your reference. But, before completing and submitting your report, you should delete this chapter, and any other non-applicable chapter or section from your document.

#### Applying Styles

You must refrain from using the font formatting tools concerning bold, italics, underline, font name, font size, font colour, highlighting, and text effects  provided under the *Font* section of the *Home* toolbar ribbon, as these alter the look and feel of text in your documents in a less-traceable way, demanding a lot of effort from you to track such changes manually and to keep them consistent throughout documents.

![The Forbidden Formatting Tools](./README-images/applying-styles-01.png)

Instead, you should make use of relevant styles. If the look and feel of these styles are not to your liking, then you should modify the styles, rather than override them in a piecemeal fashion with the formatting tools noted above. Editing of styles is outside of the scope of this documentation, however. So, please consult relevant training material and other online resources on editing styles.

The main styles that you can apply to your text are accessible via the *Styles* section of the *Home* toolbar ribbon, as shown below.

![Styles on the Home Ribbon](./README-images/applying-styles-02.png)

To see all styles available, make the *Styles Pane* visible by clicking the expansion link of the *Styles* section of the *Home* ribbon, highlighted below.

![Launching the Styles List Pane](./README-images/applying-styles-03.png)

To apply a style that applies to a whole paragraph, such as one of the heading styles or the *Normal* style, place the flashing cursor anywhere within the paragraph and click the relevant style from the *Styles* list.

In the case of some styles, such as *Emphasis*, *Strong*, *Code*, *Plain Text* and others, they can be applied either inline, to a portion of text within a paragraph, or to a whole paragraph, with a slight difference in their look and feel, depending on to which they apply. If you wish to apply the style to a portion of text within a paragraph, select and highlight the relevant text portion to be styled, then click the style from *Styles* list. To apply the style to a whole paragraph, place the flashing cursor anywhere within the paragraph and click the relevant style from the *Styles* list.

Ensure that the heading styles you use are semantically meaningful for the report structure. For example, a *Heading 2* style must be applied to a sub-heading that appears after a *Heading 1* style and a *Heading 3* style must be applied to a sub-heading that appears after a *Heading 2* style. The heading styles embedded in the template include relevant chapter and sub-chapter numbers, which are then automatically used, when you insert captions for figures, tables, and equations, to ensure that the figure, table, and equation numbers given in the captions follow the relevant preceding *Heading 1* number.

Note that you should not include any text directly under a heading style, if it is followed by sub-headings. You should arrange your sub-headings such that any introductory material in relation to the main heading is conveyed under a sub-heading titled, for example, as *Overview*. The rest of the sub-headings can then follow this, with relevant extra details provided as required.

In cases where heading numbers do not apply, such as is the case with the headings for appendices, the numbers that automatically precede the inserted heading style can be manually deleted. Note that this will affect the caption number of any figures, tables, or equations then inserted under these numberless headings and may result in invalid numbers being assigned to the figures, tables, or equations.

To add captions to figures, tables, and equations, you should select the relevant element, then click *Insert Caption* under the *References* toolbar ribbon. In the dialogue window that appears, select whether you want the caption to appear above or below the selected element, select whether the element should be classed as a figure, table, or equation, then provide a summary description of it following the automatically generated *Figure*, *Table*, or *Equation* label in the caption, before clicking *OK*.

![Inserting Captions](./README-images/applying-styles-04.png)

Note that the *Caption* style that is automatically applied this way is configured to be centre aligned. Sometimes, if the element that was captioned was itself not centred, the added caption may end up not centred. You can correct this by placing the flashing cursor anywhere within the caption text and selecting the *Caption* style to reapply it to the caption text and centre it. Ideally, the element to which the caption was added should also be centred by you for consistent alignment with its caption.

#### How Styles are Processed by Word

Word will identify the structure of your report based on the way in which heading styles have been applied. This structure is directly reflected in the *Contents* section of the document, when it is refreshed. It also indirectly affects listings under *Figures, Tables, and Equations*, as the *Caption* style used for figures, tables, and equations will be numbered based on the preceding *Heading 1* style number.

To quickly check the high-level structure of the document, as deduced by Word, make the Word *Navigation Pane* visible by selecting it from the *Show* section of the *View* toolbar ribbon, as highlighted below.

![Launching the Navigation Pane](./README-images/how-styles-are-processed-by-word-01.png)

You can then quickly jump to a particular part of the report by clicking its heading in the *Headings* tab of the *Navigation* pane.

The purpose of each section of a new document based on the template is described below.

### Cover Page

This page provides the very high-level details of the project and report. The majority of the contents on this page are automatically read and updated from the properties of the document (as discussed under step 4 under [Initialising the New Document's Properties](#initialising-the-new-documents-properties)).

The logo displayed on the page is also selected and updated or removed by you (as discussed under [Adding a Logo](#adding-a-logo)).

### Preliminary Sections

#### Overview

The preliminary sections are separated from the [Cover Page](#cover-page) and the [Main Sections](#main-sections) of the template by way of section breaks. In the preliminary sections, page numbers are given in Roman numeral form (I, II, III, IV, V, and so on).

#### Declaration

This page provides a declaration that asserts that the work carried out for the project and delivered by you in the report is your original work, that any work done elsewhere or ideas obtained have been cited by you by way of references, and that you have followed the relevant ethical guidelines in delivering your work. The statements are made up of a predefined pattern of text and a number of document properties (as discussed under step 4 under [Initialising the New Document's Properties](#initialising-the-new-documents-properties)).

Your signature is displayed on the page, as selected and updated or removed by you (as discussed under [Adding Your Signature to the Declaration](#adding-your-signature-to-the-declaration)).

#### Abstract

Under this heading, you should provide a succinct summary of the project and the contents of the report. To avoid the need to regularly revise your text here, you may choose to complete this section once you have completed the project and the other sections of the report.

It is recommended that in the summary that you provide here, you cover the following.

- The high-level purpose of the project undertaken
- The methodologies and tools applied during delivery
- The outcomes and conclusions reached by the end of the project

#### Contents

This section provides a high-level outline of the structure of your document, with associated starting page numbers and each listing having a direct link to the starting page. It is auto-generated by Word, based on the heading styles used in the document.

As you add more text and sub-headings to your document, you should force Word to update the Contents listings to reflect the latest changes. To do this, place your flashing cursor somewhere near the top of the contents text, then click *Update Table* from the tab that appears at the top left of the *Contents* area, as highlighted below.

![The *Update Table* Option](./README-images/contents-01.png)

You may then be shown a dialogue window to select how to update the table. The safest option is to select *Update entire table* before clicking *OK*. This ensures that any changes to page numbers as well as any changes to the structure of the document (such as addition and removal of headings) are reflected in the contents listing.

#### Figures, Tables, and Equations

In a similar way to the *Contents* section, this section provides listings that are automatically derived from the contents and styles in the document. In this case, however, three different listings are provided, in the order of figures, then tables, then equations. The *Caption* style text in the document are used for these listings, with the figures listing only including those captions that begin with the word *Figure*, the tables listing only including those captions that begin with the word *Table*, and the equations listing only including those captions that begin with the word *Equation*.

Each listing should be updated in a similar way to how the [*Contents*](#contents) listing is updated.

> Note that, to avoid individually updating the *Contents*, *Figures, Tables, and Equations*, and *References* listings, you can use the method described under the note under step 8 under [Initialising the New Document's Properties](#initialising-the-new-documents-properties) (by using the `Ctrl+A` keyboard key combination, to select all document contents, then pressing `F9`) to update all of these, and the contents of other fields in the document, at the same time.

#### Glossary

You can extend and populate the table in this section to provide the reader a reference for the technologies, abbreviations, and other domain-specific terms that you have mentioned in your report and their expanded descriptions. At the time of writing, the latest version of Word does not provide a tools for automatic management of a glossary. Therefore, you will have to populate the table manually, leave the flashing cursor within the table, then click *Sort* from the *Table Layout* toolbar ribbon and apply a sorting of the table based on the values in the *Term* column in the dialogue window that appears, as highlighted below.

![Sorting the Glossary](./README-images/glossary-01.png)

#### Acknowledgements

In this section you should provide text that acknowledges and thanks persons and/or services and/or service providers that provided you any guidance, supervision, or other forms of assistance in carrying out your project. If they were directly responsible for carrying out any part of the project or report-writing, you must ensure to specify what they did to ensure that you are not credited with work that they carried out. You should also provide relevant details in the relevant main sections of the document to make clear what portions of work were carried out by you and what portions were carried out by others or tools (such as generative AI tools) that you may have used.

Note that this section is not a substitute for citing your sources for claims you make in your document. Those should still be managed as references, cited within the document, at the relevant points (normally within or after each claim made, depending on reference style stipulated by your manager or institution) in the report, and listed (in the order of citation) in the [References](#references) section of the document.

### Main Sections

#### Overview

The main sections are separated from the [Preliminary Sections](#preliminary-sections) of the template by way of a section break. In the main sections, page numbers are given in the Hindu-Arabic numeral form (1, 2, 3, 4, 5, and so on).

#### Introduction

In this chapter, you should provide an overview of:

- The aims of the project,
- The reason why the project was undertaken,
- How the project was carried out,
- What assumptions were made,
- What outcomes were expected,
- What outcomes were obtained,
- What conclusions were expected,
- What conclusions were reached,
- What chapters follow this and a summary of what they will cover.

#### Background

In this chapter, you should provide any additional technical background that the reader must be aware of, to be able to better understand details in the rest of the report. This can include theories, technologies, known issues, known solutions, or anything else that is applicable. You must avoid simply referring the reader to other resources for this material, as that can cause a distraction and make it harder for them to follow and understand your report.

Add relevant sub-chapters, by way of denoting them with *Heading 2* styles (and possibly other sub-heading style levels under those), if necessary (such as to cover each theory, technology, or other background materials that need to be expanded on). 

Note that you can use the [Glossary](#glossary) section to provide general reference material for the reader.

#### Analysis

In this chapter, you should provide detailed analysis of requirements of the project.

Add relevant sub-chapters, by way of denoting them with *Heading 2* styles (and possibly other sub-heading style levels under those), if necessary to cover each requirement in turn and to break each down, if useful and necessary, into smaller requirements that are then analysed.

The level of analysis carried out and documented should be such that it clearly translates to the relevant design decisions made and documented under the follow-on [Design](#design) chapter.

#### Design

In this chapter, you should provide detailed description of solution design decisions and elements that were considered and devised during project delivery, with relevant reasoning applied also documented.

Add relevant sub-chapters, by way of denoting them with *Heading 2* styles (and possibly other sub-heading style levels under those), if necessary to cover each design element in turn and to break each down, if useful and necessary, into smaller elements that are then described.

The level of documented decision-making should be such that it clearly translates to the relevant implementation details documented under the follow-on [Implementation](#implementation) chapter.

#### Implementation

In this chapter, you should provide detailed description of solution implementation decisions and elements that were implemented as per your earlier documented design decisions, with relevant reasoning applied also documented.

Add relevant sub-chapters, by way of denoting them with *Heading 2* styles (and possibly other sub-heading style levels under those), if necessary to cover each implementation element in turn and to break each down, if useful and necessary, into smaller elements that are then described.

Note that you should not fill this chapter with minute implementation details such as code listings, CAD drawings, logs, or data records. If these are relevant to the reader, then they should be provided as details in the relevant appendices (see [Appendices](#appendices)) or other accessible resources, such as online code repositories or technical documentation.

#### Testing

In this chapter, you should provide detailed description of tests that you carried out to validate any assumptions made during analysis, design, and/or implementation and to validate any solutions or products that you implemented for the project. This includes the testing methodologies you carried out, tools and other resources (including human resources) that you used or relied on, and the outcomes of your tests.

Add relevant sub-chapters, by way of denoting them with *Heading 2* styles (and possibly other sub-heading style levels under those), if necessary to cover each testing element in turn and to break each down, if useful and necessary, into smaller elements that are then described.

#### Outcome

In this chapter, you should provide a final overview of the outcome of what you did and delivered as part of your project, including quality and applicability of any solutions or products that you implemented, any data analysed, and any outputs generated in reference to any assumptions made earlier in the project.

Add relevant sub-chapters, by way of denoting them with *Heading 2* styles (and possibly other sub-heading style levels under those), if necessary to cover the relevant detail.

Note that, as the [Conclusion](#conclusion) chapter follows this chapter, avoid making conclusions on outcomes in this chapter. If conclusions are necessary, then consider whether this and the *Conclusion* chapter should be merged into one.

#### Conclusion

In this chapter, you should provide details of conclusions that you have reached following the completion of the project and the outcomes reached. This should include such things as:

- Whether your assumptions at the beginning of the project and during analysis were proven to have been correct,
- Whether your design decisions were valid and applicable to the requirements,
- The quality of your implementation, based on its performance and test outcomes,
- Whether you would do anything differently if you were to carry out the project again, based on the knowledge that you have gained,
- Any further analysis, design, development, and studies that you believe to be necessary.

#### References

In a similar way to the *Contents* section, this section provides listings that are automatically derived from the contents of the document. In this case, however, the content on which the listings are generated are the citations of sources inserted into the body of the report (usually as evidence to support any claims being made).

The template includes one source, in the form of a reference to a Wikipedia article on reports, as an example which is cited in the [Style Reviews](#style-reviews) section, allowing at least one example reference to be noted under the *References* section. The reference/citation style selected by the template is IEEE. But this can be changed, as required.

Under the *References* toolbar ribbon, Word provides a section labelled *Citations & Bibliography*. Here, you should click *Manage Sources* to launch the source manager and add, to your document (and, optionally, the master list stored under your system user profile), the relevant sources of reference that you will cite in your document. You can then select the citation/reference *Style* that has been stipulated by your manager, supervisor, or institution (such as IEEE, Harvard-Angila, or another format listed in the style combo box). With your references included in your document and the relevant style selected, you can then insert citations to the relevant references, by placing the flashing cursor at the relevant position in the relevant sentence, clicking *Insert Citation*, and selecting from the list shown, the source of interest.

![The Citation and Bibliography Tools](./README-images/references-01.png)

If you decide to or need to change the *Style* of your citations and reference listings, you will not need to remove and re-insert your existing citations. Just select the *Style* that you need and Word will automatically update the citation formats for your existing citations to match the newly selected style.

The references listing should be updated in a similar way to how the [*Contents*](#contents) listing is updated.

> Note that, to avoid individually updating the *Contents*, *Figures, Tables, and Equations*, and *References* listings, you can use the method described under the note under step 8 under [Initialising the New Document's Properties](#initialising-the-new-documents-properties) (by using the `Ctrl+A` keyboard key combination, to select all document contents, then pressing `F9`) to update all of these, and the contents of other fields in the document, at the same time.

### Appendices

This can be one or more chapters, named in the format *Appendix \<capital_letter\> – \<subject\>*, where *\<capital_letter\>* is one of A to Z, in that order, and *\<subject\>* is a title-case short description of what the appendix holds. The context of appendices are usually reference material (such as code listings, data, results, or logs) that would not be suited for direct inclusion in chapters in the main sections of the report but should be referenced in the main sections as proof or further reading.

The template includes three empty appendices as examples that you can alter or remove as necessary, or use as heading formatting reference, if you need to include more than three appendices in your document.

### Style Previews (Remove Before Completion)

This is a temporary section included in the template to demonstrate the look and feel of the core document styles of the template and those that you are likely to see and/or use yourself, as you populate your report. Once you have completed your report, you should delete the whole of this section from your document and update the *Contents*, *Figures, Tables, and Equations*, and *References* listings prior to finalising your document (and setting its status property to *Final* accordingly).

## Making Quick Alterations to Styles Inherited from the Template

If you wish to make slight alterations to style colours, fonts, and/or paragraph spacing of your document, without modifying individual styles, you can use the *Colors*, *Fonts*, and *Paragraph Spacing* facilities under the *Document Formatting* section of the *Design* toolbar ribbon of Word, shown below. In each case, you can expand the existing options and select from one of the presets available or choose the *Customize* or *Custom* option at the end of the listings to define your own settings. You can also select and switch to one of the built-in Word templates given in the ribbon, if you so wish.

![The Quick Document Formatting Tools in Word](./README-images/making-quick-alterations-to-styles-inherited-from-the-template-01.png)

Use the contents of the temporary [Style Previews (Remove Before Completion)](#style-previews-remove-before-completion) section to quickly review the outcome of the options you selected or changes you made.

## Exporting Your Document in Portable Document Format

You may wish to or you may be required to submit your report in portable document format (PDF). To do so, follow the steps below.

1. Ensure that all references and other listings in your document have been updated.
2. Save the document (in Word format).
3. Click *File* from Word's toolbar ribbon, then click *Export* from the options given on the left.
4. Ensure that the *Create PDF/XPS Document* option is selected under *Export*, then click *Create PDF/XPS*.

    ![The Create PDF/XPS Tool](./README-images/exporting-your-document-in-portable-document-format-01.png)
    
5. On the file dialogue window that opens, click the *Options...* button and, on the *Options* dialogue window that appears, ensure that you have selected the options shown below, before clicking *OK* to apply them. These option selections ensure that your document's properties and navigation map are replicated in the PDF file.

    ![The Create PDF/XPS Tool Options](./README-images/exporting-your-document-in-portable-document-format-02.png)
    
6. Change the location and the name of the PDF file to be created, if necessary, then click *Publish* to create it.
7. If you had left the *Open after publishing* option enabled, the generated PDF file is automatically opened in the default PDF file reader of your system (if one exists).
