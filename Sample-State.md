`````
{
    entities: {

        users: {
            1:{
                id: 1,
                username: "catfish1",
                email: "cf1@gmail.com",
                notebook: [1,2],
                note: [3,4,5,7],
                tags: [1,2]
            }
            
        }

        notebooks: {
            1: {
                id: 1,
                title:"NotesCollection1",
                authorId: 1,
                notes: [3,7]
            }
            2: {
                id: 2,
                title:"NoteCollection2",
                authorId: 1,
                notes: [4,5]
            }
        }

        notes: {
            3:{
                id: 3,
                title: "note 3",
                body: "body 3",
                userId: 1,
                notebookId: [1],
                tags: [1],
            }
        }

        tags: {
            1:{
                id: 1,
                title: "word1",
                userId: "1",
            }
            2:{
                id: 2,
                title: "word2",
                userId: "1",
            }
   
        }
        
        error: {
            login: [invalid username and password],
            notebook: [],
            tag: []
        }

        ui: {
            
        }
    }
}

`````