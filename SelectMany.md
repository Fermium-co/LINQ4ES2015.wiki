**Description:**

  This method's parameter is used to extract a child collection from each parent item.
  Finally all of the child collection are combined , or flattened , into a single array.
  Let`s extend above sample employees list that employee objects include a collection of strings
  holding the skills. When the SelectMany method is used to read the Skills collections , the four 
  set of skills are extracted and the combined into a single array.

**Samples:**

```javascript
let employeesIncudeSkills = [
  { name: 'Bob', title: 'Senior Developer', salary: 40000, skills: ['ASP.NET', 'C#', 'JavaScript', 'SQL', 'XML'] },
  { name: 'Sam', title: 'Developer', salary: 32000, skills: ['ASP.NET', 'C#', 'Oracle', 'XML'] },
  { name: 'Mel', title: 'Developer', salary: 29000, skills: ['C#', 'C++', 'SQL'] },
  { name: 'Jim', title: 'Junior Developer', salary: 20000, skills: ['HTML', 'Visual Basic'] }
];

let skills = employeesIncudeSkills.asEnumerable()
  .selectMany(emp => emp.skills)
  .toArray();

console.log("*** using selectMany method to combine skills ...");
for (let index = 0; index < skills.length; index++)
  console.log(skills[index]);
```