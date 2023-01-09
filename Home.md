 # UVM Objection 
* Objections are used to stop the simulation process. 
* Using this simulator knows where to start and stop the simulation.When number of raised objections are equal to number of dropped objections then the simulation stops.
* To make the simulator when to go for extract phase we use objections.

* Components and Objects can raise and drop objections.
* It remains in the same phase till all the objections are dropped.
* These are used in **Run_Phase**.


***


## **Objections used for Components:-**
*  phase.raise_objection(this);
*  phase.drop_objection(this);

## **Objections used for Objects:-**
*  starting_phase.raise_objection(this);
*  starting_phase.drop_objection(this);

***


UVM provides an objection mechanism to allow hierarchical status communication among components which is helpful in deciding the end of test.   

There is a built-in objection for each phase, which provides a way for components and objects to synchronize their testing activity and indicate when it is safe to end the phase and, ultimately, the test end.

The component or sequence will raise a phase objection at the beginning of an activity that must be completed before the phase stops, so the objection will be dropped at the end of that activity. Once all of the raised objections are dropped, the phase terminates.

**Example:-**  

      class agent extends uvm_agent;
      task run_phase(uvm_phase phase);
      phase.raise_objection(this);
      #100;
      phase.drop_objection(this);     
      endtask

Moves from run_phase to extract_phase after 100ns after all objects are finished.

**Lets consider an example:-**
A master agent may need to complete all its write and read operations before the run phase should be allowed to stop.
In this example, typically objections can either be added in sequence or test.  

**Objection in sequence:-**
objection is raised when it started as a root sequence (a sequence which has no parent sequence), and to drop the objection when it is finished as a root sequence.

            class ex_seq extends uvm_sequence#(s_seq_item);
            task pre_body();
            // raise objection if started as a root sequence
            if(starting_phase != null)
            starting_phase.raise_objection(this);
            endtask

            task body();
            `uvm_do(req)
            endtask

            task post_body();
            // drop objection if started as a root sequence
            if(starting_phase != null)
            starting_phase.drop_objection(this);
            endtask
            endclass  

The starting_phase member is only set automatically if the sequence is started as the default sequence
for a particular phase. so objections were used in the sequence if it is default sequence for a particular phase.


**Objection in test:-**
If the sequence need to be started explicitly i.e in the test, then the objections were added in the test instead of sequence.
Below code shows how to.

         class ex_test extends uvm_test;
         task main_phase(uvm_phase phase);
         phase.raise_objection(); //rasing objection
         ex_seq.start(ex_agent.sequencer);
         phase.drop_objection();  //droping objection
         endtask
         endclass

**Note:**
When the sequence is started explicitly, the starting_phase member is null, so the sequence will not raise or drop the phase objection.  

## Set drain time    
Drain time is the time for which the simulation halts after the last objection is dropped in a phase,It is the actual time at which the phase is ended.
* We can set drain time in any phase before run phase. usually done in test.     
syntax:    

          phase.phase_done.set_drain_time(this,2);  
Here `phase` is the uvm_phase object which has handle called `phase_done` in which the function set_drain_time exists.  
code snippet:  

         class ex_test extends uvm_test;
          ......  
         task run_phase(uvm_phase phase);                                                                  
          phase.raise_objection(this);                                                                    
          phase.phase_done.set_drain_time(this,2);                                                        
          `uvm_info("Run_phase",$sformatf("%0t all ok",$time),UVM_LOW)                                    
          #5                                                                                              
          phase.drop_objection(this);                                                                     
          #2 `uvm_info("Run_phase",$sformatf("%0t dropped obj",$time),UVM_LOW)                            
         endtask 
         endclass

Here when the test `ex_test` is being called each and every phase in it is called implicitly.and in run phase we set drain time as 2 which means the whole phase takes 2 nanoseconds to finish.    
 output:  
![image](https://user-images.githubusercontent.com/113414009/211302361-454e7be4-cdda-45fe-ad66-c079aa061320.png)


[Git lablink ](https://github.com/vineethkumarv/vk/blob/master/obj_uvm.sv)    
 
## phase_ready_to_end  
* phase_ready_to_end() is called whenever the total objection count for the current phase decrements to 0.  
* For every type of phase, phase_ready_to_end will be iterated for 19 times. After this iteration, all forks will be killed.  
*  If the objection is raised and dropped in phase_ready_to_end(), it will be called again. To avoid endless loops, there is a maximum count of phase_ready_to_end() that defaults to 20.  

[Github lab link](https://github.com/vineethkumarv/vk/blob/master/ph_r_en.sv)