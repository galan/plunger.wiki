You can use the commands cat and put without any modifications. To enable ls and count you need to configure a permission in the `hornetq-configuration.xml` file.

Add to the `<security-settings>` section a new element:

    <!-- users with the admin role will be allowed to manage HornetQ using management messages -->
    <security-setting match="jms.queue.hornetq.management">
        <permission type="manage" roles="operator" />
    </security-setting>

Also the permissions `createNonDurableQueue, deleteNonDurableQueue, consume and send should have the role assigned, eg:

    <security-setting match="#">
        <permission type="createDurableQueue" roles="operator"/>
        <permission type="deleteDurableQueue" roles="operator"/>
        <permission type="createNonDurableQueue" roles="operator"/>
        <permission type="deleteNonDurableQueue" roles="operator"/>
        <permission type="consume" roles="operator"/>
        <permission type="send" roles="operator"/>
    </security-setting>




The role `operator` has to match a role you defined in the `hornetq-users.xml`file, eg:

    <user name="user" password="user123">
        <role name="operator" />
    </user>

After this you might issue a ls command via:

    pls hornetq://user:user123@localhost:5445
