#Storage Service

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