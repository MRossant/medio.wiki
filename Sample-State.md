```
{
  entities: {
   stories: {
      1: {
        id: 1,
        title: "Mastering Sample States"
        body: "The state pattern is a behavioral software design pattern that allows an object to alter its behavior when its internal state 
        changes. This pattern is close to the concept of finite-state machines. The state pattern can be interpreted as a strategy pattern, 
        which is able to switch a strategy through invocations of methods defined in the pattern's interface.

        The state pattern is used in computer programming to encapsulate varying behavior for the same object, based on its internal state. 
        This can be a cleaner way for an object to change its behavior at runtime without resorting to conditional statements and thus improve 
        maintainability.",
        authorId: 12,
      },
      2: {
        id: 2,
        title: "Javascript, a love and hate relationship",
        body: "JavaScript, often abbreviated as JS, is a programming language that conforms to the ECMAScript specification. JavaScript is 
        high-level, often just-in-time compiled, and multi-paradigm. It has curly-bracket syntax, dynamic typing, prototype-based object- 
        orientation, and first-class functions"
        authorId: 26,
      }
    },
    users: {
      12: {
        id: 12,
        name: "Alvin Zablanaskovich",
        handle: "@AZab",       
      },
      26: {
        id: 26,
        name: "John Appleseed",
        handle: "@JApp"
      }
    },
    responses: {
        1: {
           id: 1,
           body: "That's one helluva story!",
           responderId: 26,
           parentStoryId: 1
        }
    },
    claps: {
        1: {
           id: 1,
           clapperId: 12,
           clappedItemId: 1,
           clappedItemType: "story"
        }
    },
    bookmarks: {
        1: {
           id: 1,
           bookmarker_id: 12,
           bookmarked_story_id: 3
        }
    },
    follows: {
        1: {
           id: 1,
           follower_id: 12,
           followed_id: 26
        }
    }
  },
  ui: {
    loading: true/false,
    modal: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    storyForm: ["Story body cannot be blank"],
  },
  session: { currentUserId: 26 }
}
```