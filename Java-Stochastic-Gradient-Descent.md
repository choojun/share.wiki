
```
public class SGD
{
	// https://metamug.com/article/stochastic-gradient-descent-tutorial-code-by-andrew-ng.html
	// http://cs229.stanford.edu/notes/cs229-notes1.pdf
	
	public static void main(String[] args)
	{
		java.util.Random r = new java.util.Random();
		double[][] x = new double[5][2];
		double[] y = new double[5];
		for (int i = 0; i < x.length; i++)
		{
			y[i] = r.nextDouble();
			for (int j = 0; j < x[i].length; j++)
				x[i][j] = r.nextDouble();
		}

		SGD myObj = new SGD();
		myObj.stochastic(x, y);

		for (int i = 0; i < myObj.c.length; i++)
		{
			System.out.println(i+" coefficients: "+myObj.c[i]);
		}
		String data = "y: ";
		for (int i = 0; i < y.length; i++)
			data += y[i] + " ";
		data += "\n";
		data += "x: ";
		for (int i = 0; i < x.length; i++)
		{
			for (int j = 0; j < x[i].length; j++)
				data += x[i][j] + " ";
			
			data += "\n";
		}
		System.out.println(data);
	}

	final double a = 0.000001; // value of alpha
	double[] c;// coefficients

	strictfp void stochastic(double[][] x, double[] y)
	{
		c = new double[x[0].length]; // constants init as 0.0
		double[] h = new double[y.length]; // heuristics same as y
		while (examine(y, h) > 0.1)
		{
			for (int i = 0; i < y.length; i++)
			{
				// 1. calculate heuristic
				h[i] = c[0];
				for (int j = 0; j < c.length; j++)
				{
					h[i] += c[j] * x[i][j];
				}

				// 2. Calculate Error
				double delta = (y[i] - h[i]);

				// 3. update constants
				c[0] += a * delta;
				for (int j = 0; j < c.length; j++)
				{
					// update cj for xj
					c[j] += a * delta * x[i][j];
				}
			}
		}
	}

	strictfp double examine(double[] y, double[] h)
	{
		    double sum = 0.0 ; 
		    // minimizing the sum of squares
		    for(int i=0; i<y.length; i++)
		    { 
		        sum += (y[i] - h[i])*2;
		    }
		    sum = sum/2;

		    //negligible difference between errors in two consecutive iterations
		    //assign the error to be minimized to 0
		    double prevSum = 0.2;
		    if(Math.abs(prevSum - sum)< 10*-10)
		    {
				sum = 0;
		    }
		    prevSum = sum; //for taking difference in iteration    

		    //converge if error
		    System.out.println(sum);
		    return sum; 
		
	}
}
```
