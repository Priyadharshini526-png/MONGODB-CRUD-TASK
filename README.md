MONGODB-CRUD-TASK

1.CREATE OPERATION:

test> use school
// use school – To switch to (or create) the database named school.

switched to db school

school> db.students.insertOne({Name:"Rahul",Age:20,Course:"Computer Science"})
// insertOne – To add a student with details.

{ acknowledged: true, insertedId: ObjectId('68a1b79c5a6ef26babd41301') }

school> db.students.insertOne({Name:"Priya",Age:22,Course:"Mathematics"})
// insertOne – To add another student.

{ acknowledged: true, insertedId: ObjectId('68a1b9f55a6ef26babd41302') }

school> db.students.find()
// find – To display all students in the collection.

[
 { _id: ObjectId('68a1b79c5a6ef26babd41301'), Name: 'Rahul', Age: 20, Course: 'Computer Science' },
 { _id: ObjectId('68a1b9f55a6ef26babd41302'), Name: 'Priya', Age: 22, Course: 'Mathematics' }
]

2.READ OPERATION:

school> db.students.find()
// find – To display all students.

[
 { _id: ObjectId('68a1b79c5a6ef26babd41301'), Name: 'Rahul', Age: 20, Course: 'Computer Science' },
 { _id: ObjectId('68a1b9f55a6ef26babd41302'), Name: 'Priya', Age: 22, Course: 'Mathematics' }
]

school> db.students.find({Course:"Computer Science"})
// find with filter – To display students enrolled in Computer Science.

[
 { _id: ObjectId('68a1b79c5a6ef26babd41301'), Name: 'Rahul', Age: 20, Course: 'Computer Science' }
]

school> db.students.find().sort({Age:1}).limit(1)
// find with sort + limit – To show the youngest student.

[
 { _id: ObjectId('68a1b79c5a6ef26babd41301'), Name: 'Rahul', Age: 20, Course: 'Computer Science' }
]

3.UPDATE OPERATION:

school> db.students.updateOne({Name:"Priya"},{$set:{Age:23}})
// updateOne – To update Priya's age.

{ acknowledged: true, matchedCount: 1, modifiedCount: 1 }

school> db.students.find()
// Verify update

[
 { _id: ObjectId('68a1b79c5a6ef26babd41301'), Name: 'Rahul', Age: 20, Course: 'Computer Science' },
 { _id: ObjectId('68a1b9f55a6ef26babd41302'), Name: 'Priya', Age: 23, Course: 'Mathematics' }
]

school> db.students.updateMany({},{$set:{Status:"Active"}})
// updateMany – To add a new field "Status" for all students.

{ acknowledged: true, matchedCount: 2, modifiedCount: 2 }

school> db.students.find()
// Confirm field added

[
 { _id: ObjectId('68a1b79c5a6ef26babd41301'), Name: 'Rahul', Age: 20, Course: 'Computer Science', Status:"Active" },
 { _id: ObjectId('68a1b9f55a6ef26babd41302'), Name: 'Priya', Age: 23, Course: 'Mathematics', Status:"Active" }
]

4.DELETE OPERATION:

school> db.students.deleteOne({Name:"Rahul"})
// deleteOne – To remove Rahul’s record.

{ acknowledged: true, deletedCount: 1 }

school> db.students.find()
// Verify deletion

[
 { _id: ObjectId('68a1b9f55a6ef26babd41302'), Name: 'Priya', Age: 23, Course: 'Mathematics', Status:"Active" }
]

school> db.students.insertOne({Name:"Amit",Age:19,Course:"Physics",Status:"Active"})
// insertOne – Add a new student

{ acknowledged: true, insertedId: ObjectId('68a2b79c5a6ef26babd41303') }

school> db.students.find()
// Verify records

[
 { _id: ObjectId('68a1b9f55a6ef26babd41302'), Name: 'Priya', Age: 23, Course: 'Mathematics', Status:"Active" },
 { _id: ObjectId('68a2b79c5a6ef26babd41303'), Name: 'Amit', Age: 19, Course: 'Physics', Status:"Active" }
]

school> db.students.deleteMany({Age:{$lt:21}})
// deleteMany – To delete students younger than 21.

{ acknowledged: true, deletedCount: 1 }

school> db.students.find()
// Remaining record

[
 { _id: ObjectId('68a1b9f55a6ef26babd41302'), Name: 'Priya', Age: 23, Course: 'Mathematics', Status:"Active" }
]

5.ADVANCED QUERIES:

school> db.students.insertMany([
 {Name:"Kiran",Age:24,Course:"Biology",Status:"Active"},
 {Name:"Sneha",Age:21,Course:"Computer Science",Status:"Active"},
 {Name:"Vikram",Age:25,Course:"Physics",Status:"Active"}
])
// insertMany – To add multiple students at once.

{ acknowledged: true, insertedIds: {...} }

school> db.students.find().sort({Age:-1}).limit(2)
// Find top 2 oldest students

[
 { _id: ObjectId('...'), Name: 'Vikram', Age: 25, Course: 'Physics', Status:"Active" },
 { _id: ObjectId('...'), Name: 'Kiran', Age: 24, Course: 'Biology', Status:"Active" }
]

school> db.students.find({Course:/Computer Science|Physics/i})
// Regex search – To find students studying Computer Science or Physics

[
 { _id: ObjectId('...'), Name: 'Sneha', Age: 21, Course: 'Computer Science', Status:"Active" },
 { _id: ObjectId('...'), Name: 'Vikram', Age: 25, Course: 'Physics', Status:"Active" }
]
