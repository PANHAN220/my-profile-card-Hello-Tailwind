<script setup>
defineProps([
    "profileimg",
    "background",
    "name",
    "subheading",
    "followers",
    "following",
    "projects",
    "facebook",
    "instagram",
    "linkedin"

]);
</script>

<template>
    <!-- Card -->
     <div class="bg-white shadow-lg rounded-2xl w-full max-w-sm overflow-hidden text-center
     transition duration-300 hover:-translate-y-2 hover:shadow-2xl">

        <!-- Image Header Profile Picture -->
        <div class="relative min-h-32 bg-cover bg-center" :style="'background-image:url(' + background + ')'">
            <img :src="profileimg" alt="Profile Image" class="inline-block w-32 h-32 rounded-full object-center 
            object-cover border-6 border-white absolute top-full left-1/2 
            transform -translate-1/2"/>
        </div>


        <!-- Subheading -->
        <div class="px-6 pt-20 pb-6">
            <h2 class="font-bold text-gray-800 text-2xl mb-2">{{name}}</h2>

            <h3 class="text-gray-600 text-lg">{{subheading}}</h3>
        </div>

        <!-- Stats -->
        <div class="p-6 border-t border-gray-200 flex items-center justify-center gap-6">
            <!-- follower -->
             <div>
                <h4 class="text-gray-600 text-sm">Followers</h4>
                <p class="font-bold text-gray-800 text-2xl">{{followers}}</p>
             </div>

             <!-- following -->
             <div>
                <h4 class="text-gray-600 text-sm">Following</h4>
                <p class="font-bold text-gray-800 text-2xl">{{following}}</p>
             </div>

             <!-- Project -->
             <div>
                <h4 class="text-gray-600 text-sm">Projects</h4>
                <p class="font-bold text-gray-800 text-2xl">{{projects}}</p>
             </div>
        </div>

        <!-- social -->
        <div class="mb-4 flex justify-center gap-3">
            <a
            v-if="facebook"
            :href="facebook"
            target="_blank"
            rel="noopener noreferrer"
            class="px-3 py-2 rounded-lg text-sm font-semibold bg-gray-100 hover:bg-gray-200 transition"
            >
            Facebook
            </a>

            <a
            v-if="instagram"
            :href="instagram"
            target="_blank"
            rel="noopener noreferrer"
            class="px-3 py-2 rounded-lg text-sm font-semibold bg-gray-100 hover:bg-gray-200 transition"
            >
            Instagram
            </a>

            <a
            v-if="linkedin"
            :href="linkedin"
            target="_blank"
            rel="noopener noreferrer"
            class="px-3 py-2 rounded-lg text-sm font-semibold bg-gray-100 hover:bg-gray-200 transition"
            >
            LinkedIn
            </a>
        </div>

     </div>
</template>

<style scoped></style>