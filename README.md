# Detailed Guide: Single-Port RAM Generation and Simulation with Quartus Prime and ModelSim

**UVM UFSC Team: Bruno Binelli, Bruno Gabriel, Eduardo Zamboto, Júlio Cezar**  
**2025**

## Table of Contents

1. [Part 1: Generating the Memory Component (IP Catalog)](#part-1-generating-the-memory-component-ip-catalog)

   - [Step 1: Open the IP Catalog](#step-1-open-the-ip-catalog)
   - [Step 2: Select the Memory Type](#step-2-select-the-memory-type)
   - [Step 3: Initial IP Configuration Window](#step-3-initial-ip-configuration-window)
   - [Step 4: Detailed Configuration in the MegaWizard](#step-4-detailed-configuration-in-the-megawizard)
   - [Step 5: Generation and Finalization](#step-5-generation-and-finalization)

2. [Part 2: Instantiating the Memory in Verilog](#part-2-instantiating-the-memory-in-verilog)

3. [Part 3: Design Simulation (Testbench)](#part-3-design-simulation-testbench)
   - [Step 1: Create the Testbench File](#step-1-create-the-testbench-file)
   - [Step 2: Configure Quartus for Simulation](#step-2-configure-quartus-for-simulation)
   - [Step 3: Run the Simulation](#step-3-run-the-simulation)
   - [Step 4: Analyze the Results in ModelSim](#step-4-analyze-the-results-in-modelsim)

---

## Part 1: Generating the Memory Component (IP Catalog)

The goal here is to use Intel's tool to create an optimized memory block that uses the FPGA's dedicated hardware resources (M9K blocks), ensuring the best performance and efficiency. Start by creating a new project for the MAX 10 family and select the 10M50DAF4847G device.

![FPGA Family](imgs/parte1.png)

### Step 1: Open the IP Catalog

With your Quartus project open, go to **Tools > IP Catalog**. The IP Catalog panel will appear, usually on the right side of the screen. It is your library of pre-built hardware building blocks.

![Open IP Catalog](imgs/parte1_1.png)

### Step 2: Select the Memory Type

In the IP Catalog panel, navigate the tree: **Basic Functions > On-Chip Memory**. Double-click **RAM: 1-PORT**.

![Select Memory Type](imgs/parte1_2.png)

**Decision Rationale:**

- We are choosing "1-PORT" because it is the most fundamental architecture. It has a single set of buses (address, data, control) used for both reading and writing. It is the basis for understanding all other memory topologies.

### Step 3: Initial IP Configuration Window

A small window will open for you to name your new component.

![Initial IP Configuration](imgs/parte1_3.png)

- **Output file language**: Select Verilog
- **Suggested Name**: ram_sp_8x65536

Click **OK**. The main "MegaWizard" window will open.

### Step 4: Detailed Configuration in the MegaWizard

This is the most important part, where we define the behavior of our memory.

#### Window 1: Memory Size

![Memory Size Configuration](imgs/parte1_4_1.png)

- **'How wide should the 'q' output bus be?'**: Enter 8 (bits)
- **'How many 8-bits words of memory?'**: Enter 65536
- **'What should the memory block type be?'**: Select M9K

**Decision Rationale:**

- The value 65,536 comes from the calculation 64 kBytes = 65,536 Bytes. Since our word is 8 bits (1 Byte), we need 65,536 words. This defines the address bus as 16 bits, since 2^16 = 65,536.

Click **Next >**.

#### Window 2: Clock and Output Configuration

![Clock and Output Configuration](imgs/parte1_4_2.png)

- **'Which ports should be registered?'**: Select "q' output port"

**Decision Rationale:**

- Our Choice ('q' output port): By registering the output, we insert a flip-flop on the q port. This adds one clock cycle of latency to the read, but breaks the long combinational path, allowing the design to run at much higher frequencies.

Click **Next >**.

#### Window 3: Memory Initialization

![Memory Initialization](imgs/parte1_4_3_1.png)

![Configuration Finalization](imgs/parte1_4_3_2.png)

- **Our Choice**: Keep the option 'No, leave it blank'

**Decision Rationale:**

- Since we are designing a general-purpose RAM, we do not need initial values. We would use an initialization file if we were creating a ROM or a lookup table (LUT).

Click **Finish**.

### Step 5: Generation and Finalization

![Generation and Finalization](imgs/parte1_5.png)

After clicking Finish, Quartus will ask if you want to add the .qip file to the project. Click **Yes**.

**Result:** We now have a ram_sp_8x65536 component ready to be used.

---

## Part 2: Instantiating the Memory in Verilog

Now, let's create a "wrapper" module that uses the memory we generated. This will be our Device Under Test (DUT).

### Steps to Instantiate

1. Create a new Verilog file in your project (**File > New... > Verilog HDL File**)

![Create Verilog File](imgs/parte2.png)

![Create Verilog File](imgs/parte2_1.png)

1. Name the file `ram_top.v` and insert the code below

### Top Module Code (ram_top.v)

```verilog
/*
 * Top Module (DUT) that instantiates our 64 kB RAM.
 * This module serves as a wrapper for the generated IP.
 */
module ram_top (
    input wire          clk,        // Clock
    input wire [15:0]   addr,       // 16-bit address
    input wire          wr_en,      // '1' = Write, '0' = Read
    input wire [7:0]    data_in,    // 8-bit input data
    output wire [7:0]   data_out    // 8-bit output data
);

    // Instantiation of the memory component generated by the IP Catalog.
    ram_sp_8x65536 my_ram_core (
        // Port mapping by name: .ip_port(local_signal)
        .address (addr),
        .clock   (clk),
        .data    (data_in),
        .wren    (wr_en),
        .q       (data_out)
    );

endmodule
```

1. Save the file and add it to your project

![Add to Project](imgs/parte2_3.png)

1. Set ram_top as your top-level entity (**Assignments > Settings... > General**)

![Set Top-Level Entity](imgs/parte2_2.png)

---

## Part 3: Design Simulation (Testbench)

Simulation is our "virtual lab." We will create an environment to test our `ram_top`. First, make sure the path to the ModelSim-Altera executable is configured in Quartus. Go to **Tools > Options**, this will open a new window; navigate to **EDA Tool Options** and in the **ModelSim-Altera** field add the path where `modelsim.exe` is located, usually at `C:\intelFPGA_lite\20.1\modelsim_ase\win32aloem`.

![Create Testbench](imgs/parte3_0_1.png)

![Create Testbench](imgs/parte3_0_2.png)

### Step 1: Create the Testbench File

Create another new Verilog file and name it `ram_sp_testbench.v`. Insert the code from the listing below.

### Testbench Code (ram_sp_testbench.v)

```verilog
/*
 * TESTBENCH for the ram_top module.
 * This code is NOT meant to be synthesized; it is only
 * for generating stimuli and verifying behavior in simulation.
 */
`timescale 1ns / 1ps

module ram_sp_tb; // Testbenches do not have I/O ports

    // Signals we control (DUT inputs) are of type 'reg'
    reg          clk;
    reg [15:0]   addr;
    reg          wr_en;
    reg [7:0]    data_in;

    // Signals we observe (DUT outputs) are of type 'wire'
    wire [7:0]   data_out;

    // Instantiate the DUT
    ram_top dut (
        .clk      (clk),
        .addr     (addr),
        .wr_en    (wr_en),
        .data_in  (data_in),
        .data_out (data_out)
    );

    // This block generates a continuous clock with a 10 ns period (100 MHz).
    always #5 clk = ~clk;

    initial begin
        $display("Time %0t: Starting simulation. Resetting signals.", $time);
        clk <= 0;
        addr <= 16'h0000;
        wr_en <= 0;
        data_in <= 8'h00;

        #10; // Wait one clock cycle to stabilize

        // Write Operation
        $display("Time %0t: Writing 0xAA to address 0x0010.", $time);
        addr <= 16'h0010;
        data_in <= 8'hAA;
        wr_en <= 1;

        #10;

        $display("Time %0t: Writing 0xBB to address 0x0011.", $time);
        addr <= 16'h0011;
        data_in <= 8'hBB;
        // wr_en remains '1'

        #10;

        // Read Operation
        $display("Time %0t: Preparing to read address 0x0010.", $time);
        addr <= 16'h0010;
        wr_en <= 0; // Disable write to enter read mode

        #10;
        #10; // The data (0xAA) arrives at the 'data_out' output.

        $display("Time %0t: Checking output data from 0x0010. Expected: 0xAA, Received: 0x%h", $time, data_out);
        if (data_out === 8'hAA) begin
            $display(">>> SUCCESS! Data read correctly.");
        end else begin
            $display(">>> FAILURE! Incorrect data.");
        end

        #10;

        $display("Time %0t: Preparing to read address 0x0011.", $time);
        addr <= 16'h0011;

        #10;
        #10; // The data (0xBB) arrives at the 'data_out' output.

        $display("Time %0t: Checking output data from 0x0011. Expected: 0xBB, Received: 0x%h", $time, data_out);
        if (data_out === 8'hBB) begin
            $display(">>> SUCCESS! Data read correctly.");
        end else begin
            $display(">>> FAILURE! Incorrect data.");
        end

        #10;
        $display("Time %0t: Simulation finished.", $time);
        $stop;
    end

endmodule
```

### Step 2: Configure Quartus for Simulation

1. Go to **Assignments > Settings... > EDA Tool Settings > Simulation**

![Simulation Configuration](imgs/parte3_2_1.png)

![Testbench Configuration](imgs/parte3_2_2.png)

1. **Tool name**: Select ModelSim-Altera
1. **Format for output netlist**: Select Verilog HDL
1. Click the **Test Benches...** button and then **New...**

![Add Files](imgs/parte3_2_3.png)

1. **Test bench name**: Give a name, e.g., ram_sp_tb
1. **Top level module in test bench**: Enter the name of your testbench module

![Finish Configuration](imgs/parte3_2_4.png)

1. Add your `ram_sp_testbench.v` file to the **Test bench and simulation files** list
1. Click **Add**, then **OK** in all windows

![Complete Configuration](imgs/parte3_2_5.png)

### Step 3: Run the Simulation

Go to **Tools > Run Simulation Tool > RTL Simulation**. ModelSim will open and run the script automatically.

![Run Simulation](imgs/parte3_3_1.png)

### Step 4: Analyze the Results in ModelSim

- **Transcript Window (Console)**: Check whether the "SUCCESS" messages appear
- **Wave Window (Waveforms)**: Add the signals ('clk', 'addr', etc.) to the wave window to visualize the behavior and confirm the 1-cycle read latency

![Results Analysis](imgs/parte3_4_1.png)

![Waveforms](imgs/parte3_4_2.png)

## Conclusion

This guide demonstrates how to create and simulate a 64 kB Single-Port RAM using Quartus Prime and ModelSim. The process includes:

1. **IP Generation**: Using the IP Catalog to create an optimized memory component
2. **Instantiation**: Creating a wrapper module in Verilog
3. **Simulation**: Developing a complete testbench to verify functionality

The result is a functional RAM that can be used in FPGA projects, with 1 clock cycle latency for reads and immediate writes.
