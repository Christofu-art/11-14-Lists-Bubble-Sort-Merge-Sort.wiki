#creating a list
gross_items = ["moldy sandwich", "stinky sock", "half-eaten banana", "mystery goo","expired milk","expired yogurt", "onions", "moldy strawberries", "moldy bread", "expired meat"]

#gets first and last item in list
first_item = gross_items[0]
second_item = gross_items[2]
last_item = gross_items[-1]

print("The first item is a", first_item, "and the last item is ", last_item + ".")
print("items in partner's lunch", second_item + ".")
# slice the list: copy a portion of it into another list
show_and_smell_items = gross_items[1:3]
print("The items coming for 'show and smell' are:", show_and_smell_items)

#swap a list item
gross_items[2] = "Bat Paste"
print("Updated gross items:", gross_items)

#add elements
gross_items.append("mystery slime")
gross_items.insert(0, "sticky bandage")
print("list bafter adding items:", gross_items)

#remove elements
gross_items.remove("onions")
slithering_item = gross_items.pop()
print("After some items left", gross_items)
print("The slithering itemk was a " + slithering_item)

#print list length
number_of_items = len(gross_items)
print("We now have", number_of_items, "gross items.")

#check it item is in list
has_mystery_goo = "mystery goo" in gross_items
print("Do we still have mystery goo" in gross_items)
if has_mystery_goo == True:
      print("YES!")
else:
      print("No")

has_rotten_apple = "rotten apple" in gross_items
print("Do we still have rotten apple" in gross_items)
if has_rotten_apple == True:
      print("Yes")
else:
      print("No")

#loop through list
for item in gross_items:
    print("Behold the incredibly gross", item, "!")