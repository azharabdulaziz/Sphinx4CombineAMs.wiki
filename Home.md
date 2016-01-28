Lattice Combination in CMU Sphinx
 <p>
 Combining lattices requires setting the ID of start and the end of speech nodes to the same values. This is easily done by making the ID changed directly as a method in its own class.
So, the method setId(String newId) is added.  
 
     public void setId(String newId){
         	id=newId;
         }

</p>
