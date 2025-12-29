
<template>
    <div class="container">

        <div class="row my-2">
            <div class="col-6">
                <div class="input-group ">
                    <span class="input-group-text" id="basic-addon1">Owner Name</span>
                    <input type="text" v-model="ownerName"  class="form-control" placeholder="Enter Owner name" aria-label="owner" aria-describedby="basic-addon1">
                </div>
            </div>

            <div class="col-6">
                <div class="input-group ">
                    <span class="input-group-text" id="basic-addon1">Lucky # Max</span>
                    <input type="number" v-model.number="LuckyNumberMax" v-on:blur="Validate()"  class="form-control" aria-label="owner" aria-describedby="basic-addon1">
                </div>
            </div>
        </div>

        <AddContact :AddNewContact="AddContactToList" />

        <div class="row">
            <div class="col-12" v-for="contact in contacts" :key="contacts.name">
                <Contact 
                    :name="contact.name"
                    :phone="contact.phone" 
                    :ownername="contact.ownerName" 
                    :isFavorite="contact.isFavorite"
                    @UpdateFavorite="contact.isFavorite = OnUpdateFavorite($event, contact.phone)"
                />
            </div>
        </div>
    </div>
</template>

<script setup>
    import { provide, reactive, ref } from 'vue';
    import Contact from './components/Contact.vue';
    import AddContact from './components/AddContact.vue';

    const ownerName = ref("Virgile");
    const LuckyNumberMax = ref(100);
    let msg = ref('');

    provide("ChanceNumber", LuckyNumberMax);

    const contacts = reactive([
        {
            name:"Virgile",
            phone:111111111,
            ownerName: ownerName,
            isFavorite: true
        },
        {
            name:"Joseph",
            phone:222222222,
            ownerName: ownerName,
            isFavorite: true
        },
        {
            name:"Chantal",
            phone:33333333,
            ownerName: ownerName,
            isFavorite: false
        },
    ]);

    function OnUpdateFavorite(FromChild, phoneNumberFromParent){
        console.log(FromChild, phoneNumberFromParent);
        return !FromChild.isFav;
    }

    function AddContactToList(NewContactFromAddContact){
        contacts.push({
            name:NewContactFromAddContact.name,
            email:NewContactFromAddContact.email,
            phone:NewContactFromAddContact.phone,
            ownerName: ownerName,
            isFavorite: false
        });
    }

    function Validate(){
        if(LuckyNumberMax.value == ""){
            msg.value = "Max number is required";
            LuckyNumberMax.value = 0;
            alert(msg.value);
            return;
        }

        if(LuckyNumberMax.value < 0){
            msg.value = "Max number must be greater or equal to 0";
            alert(msg.value);
            return;
        }

        msg.value = "";
    }

</script>