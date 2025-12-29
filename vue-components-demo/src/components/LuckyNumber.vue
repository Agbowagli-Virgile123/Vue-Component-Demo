<template>
    <div class="float-end">
        <button class="btn btn-secondary" @click="GenerateLuckNumber()">
            <span v-if="luckNumber == 0">
                <div class="row">
                    <div class="col-6">
                        Generate Number
                    </div>
                    <div class="col-6">
                        Range(1 - {{ max }})
                    </div>
                </div>
            </span>

            <span v-else>
                <div class="row">
                    <div class="col-6">
                        {{luckNumber}}
                    </div>
                    <div class="col-6">
                       Click to generate new lucky number
                    </div>
                </div>
            </span>
        </button>
    </div>
</template>

<script setup>
import { inject, ref } from 'vue';


    let luckNumber = ref(0);

    const max = inject("ChanceNumber");

    function GenerateLuckNumber(){

        luckNumber.value = Math.floor(Math.random() * max.value);

        console.log(luckNumber.value);
    }

</script>