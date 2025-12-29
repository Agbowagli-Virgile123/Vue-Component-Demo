<template>
    <div class="bg-info rounded p-1 pb-4 my-3">
        <div class="row">
            <div class="col-6">
                <h3>Name: {{ name }}</h3>
                <p>Email: {{ email }}</p>
                <p>Phone: {{ phone }}</p>
            </div>
            <div class="col-6">
                <div class="row gap-2">
                    <div class="col-12 col-md-6 text-end">
                        <button @click="ToggleFavorite()" :class="[isFavorite ? 'btn btn-danger' : 'btn btn-success']">
                            {{ isFavorite ? "Remove From" : "Add To"}} Favorite
                        </button>
                    </div>
                    <div class="col-12 col-md-6">
                        <LuckyNumber/>
                    </div>
                </div>
            </div>
        </div>
        <p class="float-end" v-if="ownername != ''">owner Name: {{ ownername }}</p>
    </div>
</template>

<script setup>
    import LuckyNumber from './LuckyNumber.vue';
    // let email = ref("agbowagliv@gmail.com");

    const props = defineProps({
        name:{type:String, required:true}, 
        email:{type:String, required: false, default:"agbowagliv@gmail.com"},
        phone:Number, 
        ownername:String,
        isFavorite:{type:Boolean},
    });

    const emit = defineEmits(["UpdateFavorite"]);

    function ToggleFavorite(){
       emit("UpdateFavorite", {isFav:props.isFavorite, name: props.name});
    }
</script>