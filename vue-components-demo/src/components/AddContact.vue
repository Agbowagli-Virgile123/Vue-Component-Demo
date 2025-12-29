<template>
    <div class="bg-success col-12 form-control">
        <h3 class="text-center text-white">Add New Contact</h3>

        <form @submit.prevent="AddContact">
            <div class="row">
                <div class="col-12">
                    <div class="input-group my-1">
                        <span class="input-group-text" id="basic-addon1">Name</span>
                        <input type="text" v-model.trim="contact.name"  class="form-control" placeholder="name" aria-label="owner" aria-describedby="basic-addon1">
                    </div>
                </div>

                <div class="col-12">
                    <div class="input-group my-1">
                        <span class="input-group-text" id="basic-addon1">Email</span>
                        <input type="text" v-model.trim="contact.email"  class="form-control" placeholder="email" aria-label="owner" aria-describedby="basic-addon1">
                    </div>
                </div>

                <div class="col-12">
                    <div class="input-group my-1">
                        <span class="input-group-text" id="basic-addon1">Phone</span>
                        <input type="number" v-model.number="contact.phone"  class="form-control" placeholder="phone" aria-label="owner" aria-describedby="basic-addon1">
                    </div>
                </div>
                
                <div class="col-12 text-center mt-1">
                    <button class="btn btn-dark">Add Contact</button>
                </div>
            </div>
        </form>

    </div>
   
</template>

<script setup>
import { reactive } from 'vue';

    const contact = reactive({
        name:"",
        email:"",
        phone: ""
    });

    //const emit = defineEmits(["AddNewContact"])

    const props = defineProps({AddNewContact : Function})

    function AddContact(){
        
        console.log(contact);

        props.AddNewContact(contact);

        contact.name = "";
        contact.email = "",
        contact.phone = ""
    }

</script>