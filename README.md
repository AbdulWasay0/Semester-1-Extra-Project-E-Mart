# E-Mart

A Windows console shopping simulator built in C++ for first-semester programming practice. A customer can browse three departments, add products across multiple visits to the menu and review a combined bill.

## Run locally

Open [Emart Extra Project.sln](Emart%20Extra%20Project/Emart%20Extra%20Project.sln) in Visual Studio with **Desktop development with C++** installed. Build the solution and press **Ctrl + F5** to keep the console open.

The program uses `windows.h` for console colours and Windows commands to refresh the screen.

## Walk through a purchase

1. Select `1` for electronics, `2` for food or `3` for clothing.
2. Follow the department prompts to select an item and quantity.
3. Enter `Y` to add another purchase. Leave the shopping loop to display the bill.
4. Compare the two simulated checkout options. Cash on delivery adds a flat 120 to the subtotal. The online option asks for a name and eleven digits entered individually.

Use fictional details for the checkout exercise. All processing happens in the console and no payment is sent.

## Code guide

The [C++ source](Emart%20Extra%20Project/Emart%20Extra%20Project/Emart%20.cpp) keeps the shopping flow in one file.

| Function | Responsibility |
| --- | --- |
| `main` | Repeats the department menu and dispatches selections |
| `electronics`, `Food`, `clothes` | Present product choices |
| `wantToBuy`, `addProduct` | Handle purchases and record line items |
| `display`, `payment` | Present the bill and process the selected checkout option |
