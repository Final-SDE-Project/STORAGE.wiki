#Storage Service

This Service collects all kind of necessary data from data-service and external services. While it uses SOAP technologies to connect with data-service, it is connected to external adapter services using RESTful client. Communication between them is made by using JSON messages. This service sends the requested data to Business-Logic and Process-Centric services by using SOAP Protocol.

WSDL Location: https://sde-storage.herokuapp.com/ws/storage?wsdl

##Methods
* public List<Person> readPersonList();
* public Person readPerson(Long id);
* public void updatePerson(Person person);
* public Person createPerson(Person person);
* public void deletePerson( Person person);
* public List<HealthMeasureHistory> readPersonHistory( Long idPerson, String measureType);
* public List<String> readMeasureTypes();
* public HealthMeasureHistory readPersonMeasure( Long idPerson, String measureType, Long mid);
* public HealthMeasureHistory savePersonMeasure( Long id, HealthMeasureHistory healthMeasureHistory);
* public HealthMeasureHistory updatePersonMeasure(Long id, HealthMeasureHistory healthMeasureHistory);
* public MeasureDefinition readMeasureType(String measureType);
* public List<HealthMeasureHistory> readMeasureHistoriesByDate(Long idPerson, String measureType, Date before, Date after);
* public Goal updateGoal(Goal goal);
* public List<Goal> readGoalList(Long id);
* public List<Goal> readLatestGoalList(Long id);
* public Goal saveGoal(Goal goal);
* public String readBmi(double weight, double height);
* public String readQuote();