```
{
    name: String,               ⇐  Project title
    owner: String,              ⇐  Name(s) of project owners
    ownerID: String,            ⇐  Database _id of project owner (set to uploading admin when uploading from csv
    contactInfo: String,        ⇐  Email(s) of project owners
    statuses: {
        isApproved: Boolean,
        isRecruiting: Boolean, 
                                
        isProposal: Boolean,    ╗
        isActive: Boolean,      ║  5 mutually exclusive statuses
        isPaused: Boolean,      ║  
        isStopped: Boolean,     ║  One and ONLY ONE must be true
        isArchived: Boolean,    ╝
    },
    description: String,        ⇐  Long text description of the project
    gitRepo: String,            ⇐  Link to github repo
    tags: [String, ...],        ⇐  Array of tags all lowercase
    image: String,              ⇐  Unique filename created when uploading image in add project form
    date: Date                  ⇐  Automatically set to date of creation (javascript timestamp)
}
```