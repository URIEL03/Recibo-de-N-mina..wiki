Welcome to the Recibo-de-N-mina. wiki!

import javax.swing.*;

import java.awt.*;

import java.awt.event.*; 

public class Salarios extends JFrame
{
private double nomina;

private JPanel panel;

private JLabel etNombre;

private JLabel etRFC;

private JLabel etHoras;

private JLabel etTarifa;

private JLabel etSalarioBruto;

private JLabel etImpuestos;

private JLabel etSalarioNeto;

private JLabel etNomina;

private JTextField camNombre;

private JTextField camRFC;

private JTextField camHoras;

private JTextField camTarifa;

private JTextField camSalarioBruto;

private JTextField camImpuestos;

private JTextField camSalarioNeto;

private JTextField camNomina;

private JButton botCalcular;

private JButton botLimpiar;

private JButton botGenerar;

public Salarios ()
{

panel = new JPanel(new FlowLayout());

etNombre = new JLabel ("Nombre ");

etRFC=new JLabel("RFC");

etHoras = new JLabel ("Horas ");

etTarifa = new JLabel ("Tarifa ");

etSalarioBruto = new JLabel ("Salario bruto ");

etImpuestos = new JLabel ("Impuestos ");

etSalarioNeto = new JLabel ("Salario neto ");

etNomina = new JLabel ("Nomina total ");

camNombre = new JTextField ("",12);

camRFC=new JTextField ("",12);

camHoras = new JTextField ("0.0",12);

camTarifa = new JTextField ("0.0",12);

camSalarioBruto = new JTextField ("0.0",12);

camImpuestos = new JTextField ("0.0",12);

camSalarioNeto = new JTextField ("0.0",12);

camNomina = new JTextField ("0.0",12);

botCalcular = new JButton ("Calcular");

botLimpiar = new JButton ("Limpiar");

botGenerar = new JButton ("Generar");

panel.add(etNombre);

panel.add(camNombre);

panel.add(etRFC);

panel.add(camRFC);

panel.add(etHoras);

panel.add(camHoras);

panel.add(etTarifa);

panel.add(camTarifa);

panel.add(etSalarioBruto);

panel.add(camSalarioBruto);

panel.add(etImpuestos);

panel.add(camImpuestos);

panel.add(etSalarioNeto);

panel.add(camSalarioNeto);

panel.add(etNomina);

panel.add(camNomina);

panel.add(botCalcular);

panel.add(botLimpiar);

panel.add(botGenerar);

this.add(panel);

this.setSize(170, 500);

this.setLocation(300, 300);

this.setDefaultCloseOperation(JFrame.EXIT_ON_CLOSE);

this.setVisible(true);

ManejoDeEventos escuchador = new ManejoDeEventos();

botCalcular.addActionListener(escuchador);

botLimpiar.addActionListener(escuchador);

botGenerar.addActionListener(escuchador);
}

private class ManejoDeEventos implements ActionListener
{

public void actionPerformed ( ActionEvent evento )
{

double horas = Double.parseDouble(camHoras.getText());

double tarifa = Double.parseDouble(camTarifa.getText());

double salarioBruto = 0;

double impuestos = 0;

double SalarioNeto = 0;

if (evento.getSource() == botCalcular )
{

salarioBruto = horas * tarifa;

impuestos = salarioBruto * 0.0457;

SalarioNeto = salarioBruto - impuestos;

nomina += SalarioNeto;

camSalarioBruto.setText(String.valueOf(salarioBruto));

camImpuestos.setText(String.valueOf(impuestos));

camSalarioNeto.setText(String.valueOf(SalarioNeto));

camNomina.setText(String.valueOf(nomina));
}

if (evento.getSource() == botLimpiar )
{

camNombre.setText("");

camRFC.setText("");

camHoras.setText("0.0");

camTarifa.setText("0.0");

camSalarioBruto.setText("0.0");

camImpuestos.setText("0.0");

camSalarioNeto.setText("0.0");

camNomina.setText("");
}

if (evento.getSource() == botGenerar )
{

JOptionPane nominaCorteNombre = new JOptionPane();

nominaCorteNombre.showMessageDialog(null,"La nomina del mes es "+nomina);
}
}
}

public static void main( String [] args )
{

Salarios aplicacion = new Salarios();

}

}


