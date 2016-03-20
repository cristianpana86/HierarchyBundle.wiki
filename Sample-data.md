You can find below the cypher queries to create in Neo4j this hierarchy of groups:

    Company  
        <-Legal
        <-HR     
        <-Sales 
            <-Sales North America
            <-Sales EMEA	
         <-IT    
              <- Software developement  
                  <- PHP
                  <- Java

To this groups will add users, which can have different roles: manager, employee, intern etc.

-------------------------------------
Create group nodes
-------------------------------------

        CREATE  (:Group { name : 'PHP' }),
		(:Group { name : 'Java' }),
		(:Group { name : 'Software developement' }),
		(:Group { name : 'IT' }),
		(:Group { name : 'Sales EMEA' }),
		(:Group { name : 'Sales North America' }),
		(:Group { name : 'Sales' }),
		(:Group { name : 'HR' }),
		(:Group { name : 'Legal' }),
		(:Group { name : 'Company' });

------------------------------------------------
Create user nodes
------------------------------------------------

       CREATE   (:User { name : 'Obama', job:'CEO' }),
	        (:User { name : 'Tiffanie', job:'VP Legal' }), 
		(:User { name : 'Claude', job:'Other job at Legal' }), 
		(:User { name : 'Russel', job:'VP HR' }), 
		(:User { name : 'Ted', job:'VP Sales' }),
		(:User { name : 'Kyra', job:'Assistant' }),
		(:User { name : 'Neal', job:'Manager Sales North America' }),
		(:User { name : 'Karen', job:'Manager Sales EMEA' }),
		(:User { name : 'Mauro', job:'salesman EMEA' }),
		(:User { name : 'Marcelo', job:'salesman North America' }),
		(:User { name : 'Leoardo', job:'VP IT' }),
		(:User { name : 'Detra', job:'Assistant' }),
		(:User { name : 'Peter', job:'Manager Software developement' }),
		(:User { name : 'John', job:'Team leader PHP' }),
		(:User { name : 'Janice', job:'PHP developer' }),
		(:User { name : 'Kenny', job:'PHP developer' }),
		(:User { name : 'Melanie', job:'Team leader Java' }),
		(:User { name : 'Ricky', job:'Java developer' });
		

-----------------------------------------------------------------
Create Group Hierarchy. Default relation: PART_OF
-----------------------------------------------------------------

       match (a:Group {name: "Legal"}), (d:Group {name:"Company"}) create a-[:PART_OF]->d;
       match (a:Group {name: "HR"}), (d:Group {name:"Company"}) create a-[:PART_OF]->d;
       match (a:Group {name: "Sales"}), (d:Group {name:"Company"}) create a-[:PART_OF]->d;
       match (a:Group {name: "IT"}), (d:Group {name:"Company"}) create a-[:PART_OF]->d;

       match (a:Group {name: "Sales EMEA"}), (d:Group {name:"Sales"}) create a-[:PART_OF]->d;
       match (a:Group {name: "Sales North America"}), (d:Group {name:"Sales"}) create a-[:PART_OF]->d;

       match (a:Group {name: "PHP"}), (d:Group {name:"Software developement"}) create a-[:PART_OF]->d;
       match (a:Group {name: "Java"}), (d:Group {name:"Software developement"}) create a-[:PART_OF]->d;

       match (a:Group {name: "Software developement"}), (d:Group {name:"IT"}) create a-[:PART_OF]->d;


--------------------------------------------------------------------------------------
Create relation between Users and Groups.
--------------------------------------------------------------------------------------
Default relation: MEMBER_OF, the property <role> will contain statuses like: manager, employee

      match (a:User {name: "Obama"}), (d:Group {name:"Company"}) create a-[:MEMBER_OF { role: 'manager' }]->d;
      match (a:User {name: "Tiffanie"}), (d:Group {name:"Legal"}) create a-[:MEMBER_OF { role: 'manager' }]->d;
      match (a:User {name: "Claude"}), (d:Group {name:"Legal"}) create a-[:MEMBER_OF { role: 'employee' }]->d;
      match (a:User {name: "Russel"}), (d:Group {name:"HR"}) create a-[:MEMBER_OF { role: 'manager' }]->d;
      match (a:User {name: "Ted"}), (d:Group {name:"Sales"}) create a-[:MEMBER_OF { role: 'manager' }]->d;
      match (a:User {name: "Kyra"}), (d:Group {name:"Sales"}) create a-[:MEMBER_OF { role: 'employee' }]->d;
      match (a:User {name: "Neal"}), (d:Group {name:"Sales North America"}) create a-[:MEMBER_OF { role: 'manager' }]->d;
      match (a:User {name: "Karen"}), (d:Group {name:"Sales EMEA"}) create a-[:MEMBER_OF { role: 'manager' }]->d;
      match (a:User {name: "Mauro"}), (d:Group {name:"Sales North America"}) create a-[:MEMBER_OF { role: 'employee' }]->d;
      match (a:User {name: "Marcelo"}), (d:Group {name:"Sales North America"}) create a-[:MEMBER_OF { role: 'employee' }]->d;
      match (a:User {name: "Leoardo"}), (d:Group {name:"IT"}) create a-[:MEMBER_OF { role: 'manager' }]->d;
      match (a:User {name: "Detra"}), (d:Group {name:"IT"}) create a-[:MEMBER_OF { role: 'employee' }]->d;
      match (a:User {name: "Peter"}), (d:Group {name:"Software developement"}) create a-[:MEMBER_OF { role: 'manager' }]->d;
      match (a:User {name: "John"}), (d:Group {name:"PHP"}) create a-[:MEMBER_OF { role: 'manager' }]->d;
      match (a:User {name: "Janice"}), (d:Group {name:"PHP"}) create a-[:MEMBER_OF { role: 'employee' }]->d;
      match (a:User {name: "Kenny"}), (d:Group {name:"PHP"}) create a-[:MEMBER_OF { role: 'employee' }]->d;
      match (a:User {name: "Melanie"}), (d:Group {name:"Java"}) create a-[:MEMBER_OF { role: 'manager' }]->d;
      match (a:User {name: "Ricky"}), (d:Group {name:"Java"}) create a-[:MEMBER_OF { role: 'employee' }]->d;

