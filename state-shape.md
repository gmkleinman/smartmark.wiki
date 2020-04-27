```javascript```
`
{
  entities: {

    passages: {
      1: {
        id: 1,
        title: "The Raven"
        author: "Edgar Allan Poe"
        body: "Once upon a midnight dreary, while I pondered, weak and weary...",
      },
      2: {
        id: 2,
        title: "Sonnets from the Portuguese No. 43"
        author: "Elizabeth Barrett Browning"
        body: "How do I love thee? Let me count the ways...",
      },
      3: {
        id: 3,
        title: "Kerpluckit"
        author: "Grant Kleinman"
        body: "There once was a man from Kerpluckit...",
      }
    },

    users: {
      1: {
        id: 1,
        username: "Zelda",        
      },
      2: {
        id: 2,
        username: "Chewbacca",
      }
    },

    annotations: {
      1: {
        body: "Here's the line you can tell how into him she is."
        passage_id: 2,
        commenter_id: 1,
      },
      2: {
        body: "I wish he talked about this purple curtain more. Was it silky? Plush?"
        passage_id: 1,
        commenter_id: 1,
      },
      3: {
        body: "I think this part might be plagiarized."
        passage_id: 3,
        commenter_id: 2,
      },
    }

    comments: {
      1: {
        body: "This poem is more chill than any of Dickinson's."
        passage_id: 2,
        commenter_id: 1,
      },
      2: {
        body: "Wait, so is the bird like a metaphor for Batman?"
        passage_id: 1,
        commenter_id: 1,
      },
      3: {
        body: "Utter filth. Should be banned from all schools."
        passage_id: 3,
        commenter_id: 2,
      },
    }

    upvotes: {
      1: {
        annotation_id: 3,
        upvoter_id: 2,
      },
      2: {
        annotation_id: 1,
        upvoter_id: 1,
      },
      3: {
        annotation_id: 2,
        upvoter_id: 2,
      },
    }
  },

  errors: {
    login: ["Incorrect username/password combination"],
    annotations: ["Annotations cannot be blank"],
  },
  
  session: { currentUserId: 1 }
}
`