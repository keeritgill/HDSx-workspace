# AI use note

Prompt: Change visualization title to "How has mean BMI changed across survey cycles for (selected_income) adults?"
Change: ```title = paste("Mean BMI for", selected_income)``` to ```title = paste("How has mean BMI changed across survey cycles for", selected_income, "adults?")``` 
Verification: rerendered and made sure only the title changes, accordingly with the selected income group