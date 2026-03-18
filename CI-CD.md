# CI/CD Pipeline

The Lumina Blog project uses a simple CI/CD pipeline to ensure code quality and smooth deployment.

## Trigger

Pipeline runs on every push to the main branch

Pipeline also runs on every pull request (PR) to the main branch

### Steps

* Install Dependencies

* npm install

* Linting

* npm run lint

* Checks code quality and coding standards

* Testing

* npm run test

* Runs unit tests (if implemented)

* Build Application

* npm run build

* Ensures the project builds successfully before deployment

### Quality Gates

* The pipeline will fail if:

* Linting errors are detected

* Any test cases fail

* Build process fails

* Only clean and tested code is allowed to be merged into the main branch

### Security

* Dependabot is used to monitor and update project dependencies

* ESLint is used for static code analysis (SAST)

* Helps identify vulnerabilities and maintain secure coding practices

### Deployment

* The application can be deployed automatically using platforms like Vercel or Netlify

* Deployment is triggered after successful pipeline completion