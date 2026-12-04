## Baseline
- Repository: spring-petclinic/spring-petclinic-rest
- Runtime: JDK 11
- Build/test state: BUILD SUCCESS

## Request traced
- Request: GET /api/visits
- Controller: VisitRestContoller.getAllVisits()
- Service contract: Collection<Visit> findAllVisits() throws DataAccessException
- Service implementation: visitRepository.findAll()
- Repository: week02-inherited-system

## Behavioural evidence
- Relevant test: public void testGetAllVisitsSuccess() throws Exception
- What this test supports: The test does the following,
                            1: Creates a Mock Admin user
                            2: Returns the predefined visits array
                            3: Sends a mock GET request to /api/visits/, expecting JSON
                            4: Test asserts a successful request (i.e 200 OK)
                            5: Asserts that the data returned will be Unicode JSON
                            6: Asserts the first visit has id 2 and a description of "rabies shot"
                            7: Asserts the second visit has id 3 and a description of "neutered"
- What it does not establish: 
                            The Test uses a mock service, so it does not prove live functionality. Does not test the complete REST api.

## Repository orientation
- Build definition: pom.xml, springboot 2.1.5.RELEASE
- Runtime configuration: src/main/resources and by extension, src/main/resources/application.properties. Lists the port to use, context path, and information on type of repository layer (eg mySQL) and type of database (eg JDBC)
- REST code: src/main/java/rest contains the application controllers and REST endpoints.
- Tests: src/test/java, contains tests for controller model and services.
- Inherited CI: travis.yml, containing information on language used and the JDK.

## Initial engineering observations
- Observation: Repo is tidy with concerns being separated into their own folders
  - Evidence: src/main/ contains model/, rest/, security/, service/ etc.
- Observation: Documentation seems very spare, bar the assignment briefs.
  - Evidence: Lack of documentation