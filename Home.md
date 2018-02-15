Segunda clase del laboratorio lógica y programación


/**
 * @(#)OperacioneGb.java
 *
 * OperacioneGb application
 *
 * @author yaristizabal
 * @version 1.00 2018/2/14
 */
 
import java.util.Scanner;
 
public class OperacioneGb {
    
    int num1, num2;
    int suma, resta, multiplicacion, division;
    
    /*
     * yaristizabal
     * metdo main
     */
    public static void main(String[] args) {
    	OperacioneGb op = new OperacioneGb();
    	op.operacion();
    }
    
    /*
     * yaristizabal
     * metodo calcular 
     */
    public  void operacion() {
    	//inicializo el Scanner para se usado
    	Scanner sc =new  Scanner(System.in);
		
		//ingresar valores a procesar    	
    	System.out.println("Ingresa un valor"); 
    	this.num1 = sc.nextInt();
    	System.out.println("Ingresa elsegundo valor");
    	this.num2 = sc.nextInt();	    	
    	  	    	
    	//Mostrar los valores procesados como suma, resta, multiplicacion y division  	    	
		System.out.println("La suma de num1 + num2 = " + (this.num1 + this.num2) );
		System.out.println("La resta de num1 - num2 = " + (this.num1 - this.num2) );
		System.out.println("La multiplicacion de num1 * num2 = " + (this.num1 * this.num2) );
		System.out.println("La division de num1 / num2 = " + (this.num1 / this.num2) );
	}
}