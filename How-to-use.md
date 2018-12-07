Welcome to the Spanner wiki!

Using Spanner is pretty straightforward, you just need a TextView* and an array of strings that contains all your clickable entries. 

//Define your entries
        ArrayList<String> itemList = new ArrayList<>();
        itemList.add("ex_item1");
        itemList.add("ex_long_item1");
        itemList.add("ex_item2");
        itemList.add("ex_long_item1");
        itemList.add("ex_item3");

//Create a new Spanner object and initialize it with any separator character. Default is whitespace
        Spanner spanner = new Spanner(itemList , ", ");
        textView.setText(spanner.build());
        textView.setMovementMethod(LinkMovementMethod.getInstance());

Thats all, you can edit click action in the class to adjust it to your needs!

*Spanner works best with a TextView set up with wrap_content width parameter