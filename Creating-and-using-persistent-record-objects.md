     local rec = cara:createRecord()
     print(rec:getId())
     cara:setAttr("myRecord", rec)
     rec:setAttr(1, "Value 1")


     rec:setAttr("2","String 2")


     print( cara:getAttr("myRecord"):getAttr(2))
     rec:setAttr("subRecord", cara:createRecord())
     rec:getAttr("subRecord"):setAttr("Name", "R K")


     print( cara:getAttr("myRecord"):getAttr("subRecord"):getAttr("Name"))


     cara:setAttr("Author", "R K")
     print(cara:getAttr("Author"))
     print(cara:getAttr("Creation Date"))



--Output:

Lua> [executing "tt"]  --in UBL.cata

1

String 2

R K

R K

2013-10-1


Algorithm above shows how a script can create a persistent record object. It is uniquely
identified by an ordinal number automatically assigned by CARA. A reference to this
record is then stored in the dynamic attribute "myRecord" of the Repository object by
the  script.  The  record  can  have  attributes  by  itself.  The  example  shows  how  an
attribute can be indexed by either a number or a string. Records can even be nested,
i.e. a reference to a record can be stored in an attribute of another record (as done
with the attribute "subRecord").

In the last chapter we saw how a user can present and edit dynamic attributes using
the  attributes  dialog.  The  last  example  showed  how  the  algorithm  can  access  the
"Author"  and  "Creation  Date"  attributes  of  the  repository.  If  the  number  attribute
"myRecord" was also declared in the repository object type (see Figure 34), the user
would  see  it  containing  record  reference  an  an  ordinal  number.  She  could  then
change  or  delete  it  and  thus  interact  with  the  algorithm.  The  user  can  declare  the
needed attributes in the definition pane of the Exporer (see Figure 34) and has full
control  about  which  attributes  are  visible  in  the  dialog  (see  Figure  35)  or  only
accessible by scripts.
