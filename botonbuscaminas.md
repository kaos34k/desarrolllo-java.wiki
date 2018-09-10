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
    int posY;
    int posX;
    boolean mostrar;
    
    public Cuadro() {
        super();
    }
    public Cuadro(int x, int y) {
        super();
        //esto me ayuda a asiganr el valor de la mina
        double random = Math.random();
        this.mina = random > 0.9;
        
        this.posX = x;
        this.posY = y;
        this.mostrar = false;
    }

    public boolean isMina() {
        return mina;
    }

    public void setMina(boolean mina) {
        this.mina = mina;
    }    

    public int getPosY() {
        return posY;
    }

    public void setPosY(int posY) {
        this.posY = posY;
    }

    public int getPosX() {
        return posX;
    }

    public void setPosX(int posX) {
        this.posX = posX;
    }

    public boolean isMostrar() {
        return mostrar;
    }

    public void setMostrar(boolean mostrar) {
        this.mostrar = mostrar;
    }
    
    
}

