

 given two double array, calculate the correlation hierarchet struture of the data
 
###   constructor:
 *  CorHierarchet(double[] data1, double[] date2)
 *  CorHierarchet()
 
###   public methods:
 *  claStufeOne(int sizeOfWindow): despite the data durch the time window and calculate 
 *                                 the correaltion coeffizient in jede window
 *  calStufeNext(List<ArrayList<Double>> old, double threshold): calulate the cor in next 
 *                                 edage base on the item in current edage. return List<ArrayList<Double>>
 *  getStufeOne(): get the data in stufe one, return List<ArrayList<Double>>
 *  getLongestWindowInStufe(List<ArrayList<Double>> stufe): get the longest window in the given stufe
 *  getSizeOfData(): return the size of the data
 *  showStufe(List<ArrayList<Double>> stufe): display the data in gegeben stufe in screen.
 *  showStufeOne()
 *  showItem(ArrayList<Double>): display the given item in the screen
 *  readData(String name1, String name2): read data from the given file name. bedingthaft!!!
 *  getBestCW()
 
### private attrbute:
 *  int sizeOfData = 200;
 *  double[] data1;
 *  double[] data2;
 *  List<ArrayList<Double> stufe1 = new ArrayList<ArrayList<Double>>();
 *  PearsonsCorrelation cor = new PearsonsCorrelation();
 *
 *attention:
 * data.length % sizeOfWindow == 0 otherwise may throws out of range exception 
 */
