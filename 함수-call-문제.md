<pre><code>
  <blockquote>
    public void runTest(){
        MyObject myObject = new MyObject(100);
        test1(myObject);
        myObject.print();
        ArrayList<MyObject> list = new ArrayList<>();

        list.add(myObject);
        myObject.v = 99;
        list.add(myObject);
        test2(list);

        for(MyObject o : list){
            o.print();
        }
    }

    public void test1(MyObject myObj){
        myObj = new MyObject(50);
    }

    public void test2(ArrayList<MyObject> list){
        list.add(new MyObject(60));
        list = new ArrayList<>();
        list.add(new MyObject(70));
    }

    public static class MyObject{
        int v;

        public MyObject(int v) {
            this.v = v;
        }
        public void print(){
            System.out.println(String.valueOf(v));
        }
    }
  </blockquote>
</code></pre>

결과 값은?