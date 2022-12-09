                 				   		Creating an API		
1).Create an API that lists the title, description based on the category passed as an input parameter						
using System.ComponentModel.DataAnnotations;

namespace BooksAPI.Models
{
    public class Author
    {
        public int AuthorId { get; set; }
        [Required]
        public string Name { get; set; }
    }
}
Adding another class named book
using System;
using System.ComponentModel.DataAnnotations;
using System.ComponentModel.DataAnnotations.Schema;

namespace BooksAPI.Models
{
    public class Book
    {
        public int BookId { get; set; }
        [Required]
        public string Title { get; set; }
        public decimal Price { get; set; }
        public string Genre { get; set; }
        public DateTime PublishDate { get; set; }
        public string Description { get; set; }
        public int AuthorId { get; set; }
        [ForeignKey("AuthorId")]
        public Author Author { get; set; }
    }
}
2).Create an API that would save a new entry with all the relevant properties which retrieves values from the endpoint GET /entries.

Request
GET [Organization URI]/api/data/v9.0/accounts(00000000-0000-0000-0000-000000000001)/primarycontactid?$select=fullname HTTP/1.1
Accept: application/json
OData-MaxVersion: 4.0
OData-Version: 4.0
Response
HTTP/1.1 200 OK
Content-Type: application/json; odata.metadata=minimal
OData-Version: 4.0
{  
"fullname": "Rene Valdes (sample)",  
"contactid": "ff390c24-9c72-e511-80d4-00155d2a68d1"  
}

3).what are the key things you would consider when creating/consuming an API to ensure that it is secure and reliable?
•	Prioritize security.
•	Inventory and manage your APIs.
•	Use a strong authentication and authorization solution.
•	Practice the principle of least privilege.
•	Encrypt traffic using TLS.
•	Remove information that's not meant to be shared.
•	Don't expose more data than necessary.
•	Validate input.



