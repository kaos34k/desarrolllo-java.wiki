/**
 * @(#)CalcularCalificaciones.java
 *
 * CalcularCalificaciones application
 *
 * @author yaristizabal
 * @version 1.00 2018/2/21
 */
import java.util.Scanner;
 
public class CalcularCalificaciones {
	double nota1;
	double nota2;
	double nota3;
	double nota4;
	
    public static void main(String[] args) {
    	CalcularCalificaciones calCal = new CalcularCalificaciones();
    	calCal.calcularNota();
    }
	
	/**
	 * @author yaristizabal
	 * calcular nota final
	*/    
    public void calcularNota() {
   		Scanner sc = new Scanner(System.in);
   		
   		System.out.println("Ingresa la primer nota");
   		double nt1 = sc.nextDouble();
   		
   		System.out.println("Ingresa la segunda nota");
   		double nt2 = sc.nextDouble();
		
		System.out.println("Ingresa la tercera nota");
	   	double nt3 = sc.nextDouble();
   		
   		System.out.println("Ingresa la cuarta nota");
   		double nt4 = sc.nextDouble();
    	
   		//las varialbes estan configuradas con el mismo
   		this.nota1 = nt1 * 0.15;
   		this.nota2 = nt2 * 0.25;
   		this.nota3 = nt3 * 0.1;
   		this.nota4 = nt4 * 0.2;
   		double nota5 = 3.0 * 0.3 ; 
   		double notadef = this.calcularFinal(this.nota1, this.nota2, this.nota3, this.nota4, nota5);
   		
   		System.out.println("Debe sacar como nota final "+ notadef);
   	}
   	
   	/***
   	 * @author yaristizabal
   	 * calcular nota final
   	 */
   	public double calcularFinal(double nota1, double nota2, double nota3, double nota4, double nota5){	
   		double notaDF = (3.0 - (nota1 +nota2+ nota3 + nota4 + nota5)) / 0.3;
   		return notaDF;
   	}
    
}