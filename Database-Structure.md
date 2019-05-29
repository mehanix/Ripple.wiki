* prezentare - collection
    * cate un document pt fiecare topic, cu field-urile:
        * nume:string
        * desc:string
        * imagine:string


* topics - collection
    * cate un document pt fiecare topic, cu field-urile:
        * nume:string, titlul care apare in app
        * id:string, id-ul documentului
        * lectii:collection, include lectiile
            * cate un document pt fiecare lectie a topicului, cu field-urile:
                * id:string, id-ul documentului(lectiei)
                * desc:string, descrierea lectiei
                * numeTopic:string, numele topicului din care face parte
                * imagini:array de string
                * paragrafe:array de string
                * titlu:string
