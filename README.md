import java.awt.*;
import java.awt.event.*;

public class ExpenseTracker extends Frame implements ActionListener {

    
    Label titleLabel, incomeLabel, amountLabel, categoryLabel, descLabel, statusLabel, historyLabel;
    TextField incomeField, amountField, descField;
    Button calculateButton, addButton;
    Choice categoryChoice;
    TextArea summaryArea, historyArea;
    double needsBudget = 0, wantsBudget = 0, savingsBudget = 0;  
    double needsSpent = 0, wantsSpent = 0, savingsSpent = 0;     
    boolean budgetCalculated = false;                             
    int expenseCount = 0;                                       
    
    public ExpenseTracker() {
        setTitle("Smart Income & Expense Tracker");
        setSize(600, 660);
        setLayout(null);  
        titleLabel = new Label("Smart Income & Expense Tracker");
        titleLabel.setFont(new Font("Arial", Font.BOLD, 18));
        titleLabel.setBounds(150, 35, 350, 30);
        add(titleLabel);
        incomeLabel = new Label("Monthly Income (Rs.):");
        incomeLabel.setBounds(20, 80, 150, 25);
        add(incomeLabel);

        incomeField = new TextField();
        incomeField.setBounds(180, 80, 150, 25);
        add(incomeField);

        calculateButton = new Button("Calculate Budget");
        calculateButton.setBounds(350, 80, 150, 25);
        calculateButton.addActionListener(this);
        add(calculateButton);


        summaryArea = new TextArea("", 5, 60, TextArea.SCROLLBARS_NONE);
        summaryArea.setBounds(20, 120, 560, 110);
        summaryArea.setEditable(false);
        add(summaryArea);


        amountLabel = new Label("Expense Amount:");
        amountLabel.setBounds(20, 250, 150, 25);
        add(amountLabel);

        amountField = new TextField();
        amountField.setBounds(180, 250, 150, 25);
        add(amountField);

        categoryLabel = new Label("Category:");
        categoryLabel.setBounds(20, 285, 150, 25);
        add(categoryLabel);

        categoryChoice = new Choice();
        categoryChoice.add("Needs");
        categoryChoice.add("Wants");
        categoryChoice.add("Savings");
        categoryChoice.setBounds(180, 285, 150, 25);
        add(categoryChoice);

        descLabel = new Label("Description:");
        descLabel.setBounds(20, 320, 150, 25);
        add(descLabel);

        descField = new TextField();
        descField.setBounds(180, 320, 300, 25);
        add(descField);

        addButton = new Button("Add Expense");
        addButton.setBounds(180, 360, 150, 30);
        addButton.addActionListener(this);
        add(addButton);


        statusLabel = new Label("Enter your income and click Calculate Budget.");
        statusLabel.setBounds(20, 400, 560, 25);
        add(statusLabel);

 
        historyLabel = new Label("Expense History:");
        historyLabel.setBounds(20, 435, 200, 25);
        add(historyLabel);

        historyArea = new TextArea("", 8, 60, TextArea.SCROLLBARS_VERTICAL_ONLY);
        historyArea.setBounds(20, 465, 560, 170);
        historyArea.setEditable(false);
        add(historyArea);

    
        addWindowListener(new WindowAdapter() {
            public void windowClosing(WindowEvent e) {
                dispose();
                System.exit(0);
            }
        });

        setVisible(true);
    }
    public void actionPerformed(ActionEvent e) {
        if (e.getSource() == calculateButton) {
            calculateBudget();
        } else if (e.getSource() == addButton) {
            addExpense();
        }
    }


    void calculateBudget() {
        double income;
        try {
            income = Double.parseDouble(incomeField.getText().trim());
        } catch (NumberFormatException ex) {
            statusLabel.setText("Error: Please enter a valid number for income.");
            return;
        }

        if (income <= 0) {
            statusLabel.setText("Error: Income must be greater than 0.");
            return;
        }

        needsBudget = income * 0.50;
        wantsBudget = income * 0.30;
        savingsBudget = income * 0.20;


        needsSpent = 0;
        wantsSpent = 0;
        savingsSpent = 0;
        expenseCount = 0;
        historyArea.setText("");
        budgetCalculated = true;

        updateSummary();
        statusLabel.setText("Budget calculated successfully.");
    }

 
    void addExpense() {
        if (!budgetCalculated) {
            statusLabel.setText("Error: Calculate your budget first.");
            return;
        }

        double amount;
        try {
            amount = Double.parseDouble(amountField.getText().trim());
        } catch (NumberFormatException ex) {
            statusLabel.setText("Error: Please enter a valid number for the expense amount.");
            return;
        }

        if (amount <= 0) {
            statusLabel.setText("Error: Expense amount must be greater than 0.");
            return;
        }

        String description = descField.getText().trim();
        if (description.equals("")) {
            statusLabel.setText("Error: Please enter a description.");
            return;
        }

        String category = categoryChoice.getSelectedItem();

        if (category.equals("Needs")) {
            double remaining = needsBudget - needsSpent;
            if (amount > remaining) {
                statusLabel.setText("Error: Not enough balance in Needs. Remaining: Rs. " + format(remaining));
                return;
            }
            needsSpent = needsSpent + amount;
        } else if (category.equals("Wants")) {
            double remaining = wantsBudget - wantsSpent;
            if (amount > remaining) {
                statusLabel.setText("Error: Not enough balance in Wants. Remaining: Rs. " + format(remaining));
                return;
            }
            wantsSpent = wantsSpent + amount;
        } else {
            double remaining = savingsBudget - savingsSpent;
            if (amount > remaining) {
                statusLabel.setText("Error: Not enough balance in Savings. Remaining: Rs. " + format(remaining));
                return;
            }
            savingsSpent = savingsSpent + amount;
        }


        expenseCount++;
        historyArea.append(expenseCount + ". " + description + " | " + category + " | Rs. " + format(amount) + "\n");

        updateSummary();
        statusLabel.setText("Expense added successfully.");

        amountField.setText("");
        descField.setText("");
    }

    void updateSummary() {
        String text = "";
        text = text + "Category   Allocated      Spent          Remaining\n";
        text = text + "----------------------------------------------------\n";
        text = text + "Needs      " + format(needsBudget) + "    " + format(needsSpent) + "    " + format(needsBudget - needsSpent) + "\n";
        text = text + "Wants      " + format(wantsBudget) + "    " + format(wantsSpent) + "    " + format(wantsBudget - wantsSpent) + "\n";
        text = text + "Savings    " + format(savingsBudget) + "    " + format(savingsSpent) + "    " + format(savingsBudget - savingsSpent) + "\n";
        summaryArea.setText(text);
    }

    
    String format(double value) {
        return String.format("%.2f", value);
    }


    public static void main(String[] args) {
        new ExpenseTracker();
    }
}
