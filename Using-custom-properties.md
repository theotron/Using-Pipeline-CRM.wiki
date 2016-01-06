##Adding custom properties

Pipeline objects come with a set of pre-built properties (e.g. Name, Email). To add custom properties, create new Document Types using the following naming convention:

- Pipeline: pipelineMain
- Organisation: pipelineOrganisation
- Contact: pipelineContact

Add tabs and properties as you would for a normal doc type - the properties will be editable using their normal editors! - in the Pipeline UI.

_NB you can set the doc types in config/pipeline.config_

##Updating custom properties with code

Among others, this feature can be useful for letting users manage their profile information. The code below will display and save custom properties for a Member linked to a Contact.

```csharp

@using PipelineApp.Services;
@using PipelineApp.Models;

@inherits Umbraco.Web.Mvc.UmbracoTemplatePage

@{
    Layout = "Members.cshtml";

    // Get current member
    var member = Membership.GetUser();
    if (member == null)
    {
        Response.Redirect("/");
    }
        
    // Call the Pipeline service to get the Contact
    var contactService = new ContactService();    
    var contact = contactService.GetByEmail(member.Email);
      
    if (contact != null && IsPost)
    {
        // Create a new dictionary with new properties
        var customProps = new Dictionary<string, dynamic>()
        {
            {"dob", Request["dob"]},
            {"favouriteColour", Request["favouriteColour"]},
            {"twitterHandler", Request["twitterHandler"]}
        };

        // Update and Save
        contact.UpdateProperties(customProps).Save();
                        
        <div class="card green darken-2">
            <div class="card-content white-text">Your changes have been saved.</div>
        </div>
    }

    <div class="row">
        <form class="col s12" method="post">
            <div class="row">
                <div class="input-field col s12">
                    <label>DOB</label>
                    <input type="text" name="dob" placeholder="Date of birth" value="@contact.GetPropertyValue("dob")" />
                </div>
            </div>
            <div class="row">
                <div class="input-field col s12">
                    <label>Favourite colour</label>
                    <input type="text" name="favouriteColour" placeholder="E.g. blue" value="@contact.GetPropertyValue("favouriteColour")" />
                </div>
            </div>
            <div class="row">
                <div class="input-field col s12">
                    <label>Twitter handler</label>
                    <input type="text" name="twitterHandler" placeholder="E.g. @("@bob")" value="@contact.GetPropertyValue("twitterHandler")" />
                </div>
            </div>
            <button class="btn waves-effect waves-light">Save</button>
        </form>
    </div>
}

```