def draw_abraham_lincoln():
    height = 30
    width = 50

    print("Generating portrait of Abraham Lincoln...\n")

    for row in range(height):
        current_line = ""
        
        for col in range(width):
            char = " " 

            if 2 <= row <= 9:
                if 18 <= col <= 31:
                    char = "#"
            
            elif row == 10:
                if 15 <= col <= 34:
                    char = "="
            
            elif 11 <= row <= 13:
                if 19 <= col <= 30:
                    char = "."
            
            elif row == 14:
                if 19 <= col <= 30:
                    char = "|"
                    if col == 21 or col == 28:
                        char = "0"

            elif 15 <= row <= 16:
                if 19 <= col <= 30:
                    char = "."
                    if col == 24 or col == 25:
                        char = "L"

            elif 17 <= row <= 20:
                if 18 <= col <= 31:
                    char = "}" 
                    if row == 18 and 22 <= col <= 27:
                        char = "-"
            
            elif row == 21:
                if 20 <= col <= 29:
                    char = "}"

            elif row == 22:
                if 21 <= col <= 28:
                    char = "M"
                elif 18 <= col <= 31:
                    char = "\\"

            elif 23 <= row <= 28:
                if 5 <= col <= 18:
                     if col + row > 28:
                         char = "@"
                
                elif 31 <= col <= 44:
                     if col - row < 15:
                         char = "@"
                
                elif 19 <= col <= 30:
                    char = ":"
                    if 24 <= row <= 26 and 24 <= col <= 25:
                        char = "*"

            current_line = current_line + char
        
        print(current_line)

draw_abraham_lincoln()
