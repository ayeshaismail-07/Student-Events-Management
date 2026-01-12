# Student-Events-Management
A web-based **Student Events Management System** built using **ASP.NET Core MVC** to manage and organize student events efficiently within an educational institution.

---

##  Project Overview

The Student Events Management System provides a centralized platform for managing student-related events. Administrators can create, update, and delete events, while students can view event details. The system follows a clean **MVC architecture** and integrates with a relational database using **Entity Framework Core**.

---

##  Features

- Create, update, and delete student events  
- View event details (title, date, venue, description)  
- ASP.NET Core MVC architecture  
- Entity Framework Core database integration  
- Responsive UI using HTML, CSS, Bootstrap  
- Client-side and server-side validation  

---

##  Tech Stack

### Backend
- ASP.NET Core MVC  
- C#  
- Entity Framework Core  

### Frontend
- HTML5  
- CSS3  
- Bootstrap  
- JavaScript  
- jQuery  

### Database
- SQL Server / LocalDB  

---

##  Project Structure

Student Events Management/
│
├── Controllers/
│ └── EventController.cs
│
├── Models/
│ └── Event.cs
│
├── Views/
│ ├── Event/
│ │ ├── Index.cshtml
│ │ ├── Create.cshtml
│ │ ├── Edit.cshtml
│ │ └── Details.cshtml
│ └── Shared/
│ └── _Layout.cshtml
│
├── wwwroot/
│ ├── css/
│ ├── js/
│ └── lib/
│
├── appsettings.json
├── Program.cs
├── Student Events Management.csproj
└── README.md

yaml
Copy code

---

##  Installation & Setup

### Prerequisites
- .NET SDK (Latest)
- Visual Studio 2022 or later
- SQL Server / LocalDB

### Steps

1. Clone the repository:
   ```bash
   git clone https://github.com/your-username/student-events-management.git
Open the project in Visual Studio.

Update the database connection string in appsettings.json:

json
Copy code
"ConnectionStrings": {
  "DefaultConnection": "Server=(localdb)\\MSSQLLocalDB;Database=StudentEventsDB;Trusted_Connection=True;"
}
Apply migrations:

bash
Copy code
Update-Database
Run the application using F5.

## Validation
Client-side validation using jQuery Validation

Server-side validation using Data Annotations

## Learning Outcomes
Understanding ASP.NET Core MVC architecture

Implementing CRUD operations using Entity Framework Core

Database connectivity and migrations

Frontend and backend integration

## Future Enhancements
User authentication and role management

Event registration system

Email notifications

Admin dashboard and analytics

## License
This project is developed for educational purposes and is free to use and modify.

## Author
Ayesha Ismail
BS Software Engineering
Student Events Management Syste
