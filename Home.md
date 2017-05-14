Welcome to the JComboBox-Search wiki!
package hol;

import java.awt.Dimension;
import java.awt.FlowLayout;
import java.awt.MouseInfo;
import java.awt.PointerInfo;
import java.awt.datatransfer.DataFlavor;
import java.awt.datatransfer.UnsupportedFlavorException;
import java.awt.event.ActionEvent;
import java.awt.event.ActionListener;
import java.io.File;
import java.io.IOException;
import java.util.List;

import javax.swing.*;

import org.openqa.selenium.Point;
import org.openqa.selenium.interactions.Mouse;

@SuppressWarnings("serial")

public class TestDragNDropFiles extends JPanel  implements ActionListener {
public static JPanel mainPanel;	 
public int an;

FileListTransferHandler bn;


static  JTextField text;	
	static JButton button;
	static JTextArea ta;
	public static JComboBox list;

	static JFrame frame = new JFrame("FileDragDemo");;
	
	static FlowLayout flow;
	
	//This is starting first when compiling.
	public TestDragNDropFiles() {
		if(frame.isVisible()==false){

			   
			   
			framestart();
						   
			mainPanel = new TestDragNDropFiles();
			   
			   frame.getContentPane().add(mainPanel);
			  
	   }
	   
	   




}
      
      
      
      
   

   
   
   
   //This is second step starting.
   private static void cgui() {
	   
	   
	  
	   frame.dispose();
	   
	      }

   public static void main(String[] args) {
	   TestDragNDropFiles dam=new TestDragNDropFiles();

      }

public static void framestart(){
	
	list = new JComboBox();
	text=new JTextField();

	list.setTransferHandler(new FileListTransferHandler(list));	
	
	
  
  flow=new FlowLayout();
  
  
  
  
  ta = new JTextArea(1, 20);
  
  
  
  
  
  Dimension d = list.getPreferredSize();
  list.setPreferredSize(new Dimension(300, d.height*2));
  

  frame.setLayout(new FlowLayout());
  
  
  ta.setText("Enter File extensions to narrow.");
  frame.add(list);
  frame.add(ta);

 
  frame.setDefaultCloseOperation(JFrame.EXIT_ON_CLOSE);
    
  
  frame.pack();
  frame.setLocationByPlatform(true);
  frame.setSize(400,200);
  
  
  frame.setVisible(true);
  
  
  

}

public void actionPerformed(ActionEvent a){
	System.out.println("is working");
	
	
}


}



//__________________________________________________________________
@SuppressWarnings("serial")
class FileListTransferHandler extends TransferHandler {
	
	
	
	private JComboBox list;
	//This is the first one starting.
   public FileListTransferHandler(JComboBox list) {
	
	
	   this.list = list;
   }

   public int getSourceActions(JComponent c) {
	   
	   return COPY_OR_MOVE;
      
   }

   
   //This is the second step.
   public boolean canImport(TransferSupport ts) {
	   
	   return ts.isDataFlavorSupported(DataFlavor.javaFileListFlavor);
   }

   
   //This is third step starting.
   public boolean importData(TransferSupport ts) {
		try {
			list.removeAllItems();
			   TestDragNDropFiles tn=new TestDragNDropFiles();
			   String abee=tn.ta.getText();
			   String [] abq=abee.split(" ");
			   
			   
			   
			   
			for (int rr=0;rr<abq.length;rr++){
					   
			   
			   
			   
	         @SuppressWarnings("rawtypes")
	         List data = (List) ts.getTransferable().getTransferData(
	               DataFlavor.javaFileListFlavor);
	         
	       
	       String []amb=data.toString().toUpperCase().split(",");
	         
	       
	        	 
	        	 
	         
	       
	       
	       
	       if (data.size() < 1) {
	            return false;
	         }
	       
	       
	    
	         for (Object item : data) {
	        	 
String con=abq[rr];
  	 
	        	 
	        	 
	        	File file = (File) item;
	            String abm=file.getAbsolutePath();
	            
if (abm.contains(con)){	            
	         
	            list.addItem(item);}
	           
	         }
	         

	         
	         
	         
	         
	         
	         //This is to loop through list of all items in the box.
	         //for(int ira=0;ira<listModel.size();ira++){
	         //System.out.println(listModel.get(ira).toString());
	         //}
	         
			}
			tn.ta.setText("");
	         
	                  

			return true;     } catch (UnsupportedFlavorException e) {
	    	  
	    	  return false;
	      } catch (IOException e) {
	    	  System.out.println("Ended here");
	    	  return false;
	      }
		   

	
	
			   
			   
	   
	   
	   
   }
}
