Welcome to the ofbiz-training wiki!

   # "Party"
   	{
   	"partyId":"10001"
	"firstName":"Bhaskar",
	"lastName":"Kushwah",
	"brithday":04-05-19999
	"gender":"M",
	"height":"5.7",
	"weight":"55",
	"occupation”:" Enterprise Java Developer"
	}
 # "roleType”
		{
		“roleTypeId” : “Customer”
		}	
 # “contactMech”	
		{
		“contactMechId” : “CM01”,
		“contactMechTypeId” : “POSTAL_ADDRESS”
		}

 # "postalAddress”
                {
			“contactMechId” : “CM01”,
			“toName”: “bhaskar kushwah”,
			address1”: “khargone”,
			“city”: “khargone”,
			“postalCode” : “452001”,
			“countryGeoId” : “IND”
			“stateProvinceGeoId” : “MP”
		},
		
 # “partyContactMech” 
			{
			“partyId” : “10001”,
			“contactMechId” : “CM01”
			“fromDate” : “2022-07-29 00:00:00.000”
			}
 # "ContactMech” 
			{
			“contactMechId” : “GL1”,
			“contactMechTypeId”:“GERNRAL_LOCATION”,
			}
 # “PartyContactMech” 
			{
			“partyId” : “10001”,
			“contactMechId” : “GL1”
			“fromDate” : “2022-07-29 00:00:00.000” 
			}
 # “ContactMech” 
			{
			“contactMechId” : “GL1”,
			“contactMechTypeId”:“GERNRAL_LOCATION”,
			}
# “PartyContactMech” :
			{
			“partyId” : “10001”,
			“contactMechId” : “GL1”
			“fromDate” : “2022-07-29 00:00:00.000” 
			}

# "GERNRAL_LOCATION" :
		{
			"name":"Hotwax Systems"
			"houseNo":"80",
			"streetAddress":"Scheme Number 78",
			"area":"Part II, Vijay Nagar",
			"city":"Indore",
			"state":"Madhya Pradesh",
			"country":"India",
			"postalCode":"452010",
			"addressType":"Office"
		}

}
Queries to insert the data
01:-Insert into Person (party_Id,first_Name,last_Name,gender,birth_Date,height,weight,Occupation)VALUES(‘10001’,‘Bhasakar’,‘Kushwah',‘M’,‘1999-0504’,170,55,‘Enterprise Java Developer’)
02:-Insert into Role_Type(role_Type_Id) VALUES (‘Employee’)

03:-Insert into Party_Role (party_Id,role_Type_Id)VALUES(‘10001’,‘Employee)

04:-insert into Contact_Mech(contact_Mech_Id,contact_Mech_Type_ID) values(‘CM01’,‘POSTAL_ADDRESS’)

05:-insert into Postal_Address(contact_Mech_Id,to_Name,address1,city,postal_Code,country_Geo_Id,state_Province_Geo_Id) values (‘CMO1’,‘Bhaskar Kushwah','khargone’,‘Khargone’,‘451001’,‘IND’,‘MP’)

06:-insert into Party_Contact_Mech(party_Id,contact_Mech_Id,from_Date) values(‘10001’,‘CM01’,‘2022-07-29 00:00:00.000’)

07:-Insert into Contact_Mech(contact_Mech_Id,contact_Mech_Type_ID) values(‘GL01’,‘POSTAL_ADDRESS’)

08:-Insert into Postal_Address(contact_Mech_Id,to_Name,address1,city,postal_Code,country_Geo_Id,state_Province_Geo_Id)VALUES (‘GL01’,‘Hotwax Systems','Scheme Number 78 Part II, Vijay Nagar’,‘Indore’,‘452010’,‘IND’,‘MP’)

09:-Insert into Party_Contact_Mech(party_Id,contact_Mech_Id,from_Date) values(‘10001’,‘GL01’,‘2022-07-29 00:00:00.000)

10:-insert into Contact_Mech(contact_Mech_Id,contact_Mech_Type_ID,info_String) values(‘E01’,‘EMAIL_ADDRESS’,‘bhsakar@gmail.com’)

11:-Insert into Party_Contact_Mech(party_Id,contact_Mech_Id,from_Date) values(‘10001’,‘E01’,‘2022-07-29 00:00:00.000’)



# # 