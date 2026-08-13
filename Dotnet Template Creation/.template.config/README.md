Step 1: Add parent directory .template.config in the root of the project you want to use as template.
Step 2: Edit template.json:
{
    "author": "authorName",
    "name": "Template Title",
    "description": "Here goes the description of the Template",
    "identity": "authorName.TemplateTitle",
    "shortName": "short-title",
    "tags": {
        "language": "C#",
        "type": "project"
    },
    "sourceName": "Current Solution Name To be replaced with Project Template" --> important!
}

Step 3: Open Rider
Step 4: [New Solution]
Step 5: [Manage Templates]
Step 6: [Install Template]
Step 7: Select Template Root-Directory ("C..\ProjectTemplate\")

Now There should be a new Entry when selecting the template within the custum section (new if done correcty) with the Template Name.