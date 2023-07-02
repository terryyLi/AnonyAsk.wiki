# User:

```
{
    username: string,
    posts: Post[]
}
```

example:

'''
{
    username: "user1",
    posts: [Post1, Post2]
}
'''

# Post:

'''
{
    title: string,
    time: time,
    conversations: Conversations[], 
}
'''

example:

'''
{
    title: "I feel happy",
    time: "2023-06-29",
    conversations: [Conversation1, Conversation2, Conversation3], 
}
'''

# Conversation:

'''
{
    question: Question,
    answer: Answer,
}
'''

example:

'''
{
    question: Question1,
    answer: Answer1,
}
'''

# Question:

'''
{
    question: string,
    time: time,
}
'''

example:

'''
{
    question: "how are you?",
    time: "2023-06-29",
}
'''

# Answer:

'''
{
    content: string,
    time: time,
}
'''

example:

'''
{
    content: "I'm fine",
    time: "2023-06-29",
}
'''