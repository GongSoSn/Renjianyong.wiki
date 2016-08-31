` @Test
    public void isEmptyTest() {
        String test01 = "";
        String test02 = null;
        System.out.println("API isEmpty : " + test01.isEmpty());
        System.out.println("API isEmpty : " + test02.isEmpty());
        System.out.println("****************************");
        System.out.println("StringUtils isEmpty : " + StringUtils.isEmpty(test01));
        System.out.println("StringUtils isEmpty : " + StringUtils.isEmpty(test02));
    }`