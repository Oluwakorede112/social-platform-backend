# FastAPI AWS

A FastAPI-based backend for a social media application, integrated with AWS services for deployment.

## Features

- **FastAPI Backend**: High-performance Python web framework.
- **Database**: PostgreSQL with SQLAlchemy ORM.
- **Authentication**: JWT-based authentication with bcrypt password hashing.
- **AWS Integration**: Ready for deployment on AWS.

## Prerequisites

- Python 3.8+
- PostgreSQL
- AWS Account (for deployment)

## Installation

1. Clone the repository:
   ```bash
   git clone <repository-url>
   cd fastapi-aws
   ```

2. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```

## Configuration

Create a `.env` file in the `api/` directory with the following variables:

```env
DATABASE_URL=postgresql://user:password@host:port/dbname
AUTH_SECRET_KEY=your_secret_key
AUTH_ALGORITHM=HS256
API_URL=http://localhost:3000
```

## Usage

Run the development server:

```bash
uvicorn api.main:app --reload
```

The API will be available at `http://localhost:8000`.

## Deployment

To deploy to AWS, you can use services like:
- **AWS Elastic Beanstalk**: For easy deployment and scaling.
- **AWS ECS/EKS**: For containerized deployment.
- **AWS Lambda**: For serverless deployment.

### Docker

Build the Docker image:
```bash
docker build -t fastapi-aws .
```

Run the container:
```bash
docker run -p 8000:8000 fastapi-aws
```

## License

This project is licensed under the MIT License.
