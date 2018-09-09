/*
 * To change this license header, choose License Headers in Project Properties.
 * To change this template file, choose Tools | Templates
 * and open the template in the editor.
 */
package buscaminas;

import javax.swing.JButton;


/**
 *
 * @author GAMER 104
 */
public class Cuadro extends JButton{
    private boolean mina;

    public Cuadro() {
        super();
        //esto me ayuda a asiganr el valor de la mina
        double random = Math.random();
        if(random > 0.9){
            this.mina =  true;
        } else {
            this.mina =  false;
        }
    }

    public boolean isMina() {
        return mina;
    }

    public void setMina(boolean mina) {
        this.mina = mina;
    }
    
    
    
    
    
}
