Owner: Albin Nilsson

### This is a API for video management, storing metadata in Azure SQL and video files in Azure blob storage. However it was not used in the demo and not implemented in the frontend so testing is limited and it may contain some bugs.

### Features
- Upload videos via form-data
- Store video metadata in SQL Server 
- Store video files in Azure Blob Storage
- Generate time-limited SAS URLs for steaming
- Get video by ID or by CourseId + LessonId
- Delete videos (blob + metadata)
- JWT authentication (configurable)

### Tech Stack
- C#
- .NET 10.0
- ASP.NET Core Web API
- Entity Framework Core
- Azure SQL
- Azure Blob Storage
- JWT Bearer
- Scalar

### API Endpoints
| Method | Route                                           | Description              |
| ------ | ----------------------------------------------- | ------------------------ |
| GET    | `/api/videos/{id}`                              | Get video by ID          |
| GET    | `/api/videos/by-course-lesson?courseId=&lessonId=` | Get video by course+lesson |
| POST   | `/api/videos`                                   | Upload a new video       |
| DELETE | `/api/videos/{id}`                              | Delete a video           |

For more information visit /docs to see scalar documentation.

### How to run
#### Requirements
- .NET 10.0 SDK
- SQL Database
- Azure Storage Account with storage container

#### Configure following variables in appsettings.Development.json
- `ConnectionStrings:DefaultConnection`
- `Azure:BlobStorage:ConnectionString`
- `Azure:BlobStorage:ContainerName`

#### Run locally
- cd (your repo clone location)/lms-video-service/src/VideoService.Api
- dotnet restore
- dotnet ef database update
- dotnet run
Open http://localhost:5056/docs to view the scalar documentation.

### Azure Deployment
The service is deployed to Azure via GitHub Actions CI/CD.
URL: http://lms-video-service.azurewebsites.net
Scalar: http://lms-video-service.azurewebsites.net/docs

### Frontend
This service has not yet been implemented in the frontend.
