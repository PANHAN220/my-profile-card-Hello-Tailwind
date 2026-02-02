<script setup>
import ProfileCard from './components/ProfileCard.vue';

</script>

<template>
    <div class="flex items-center justify-center gap-8 min-h-screen bg-gradient-to-br from-orange-400 to-yellow-300">
    <ProfileCard
    background="./src/assets/background.jpg"
    profileimg="./src/assets/profileimg1.jpg"
    name="Sakdichot Hanruangdej"
    subheading="Student, 20, BKK"
    followers="90k"
    following="100K"
    projects="100"
    facebook="https://www.facebook.com/"
    instagram="https://www.instagram.com/"
    linkedin="https://www.linkedin.com/"
    />

    <ProfileCard
    background="./src/assets/background.jpg"
    profileimg="./src/assets/profileimg2.jpg"
    name="Thanaphat Boonruck"
    subheading="Student, 19, BKK"
    followers="100k"
    following="150K"
    projects="120"
    facebook="https://www.facebook.com/"
    instagram="https://www.instagram.com/"
    linkedin="https://www.linkedin.com/"
    />
    
    <ProfileCard
    background="./src/assets/background.jpg"
    profileimg="./src/assets/profileimg3.jpg"
    name="Chayanon Maksakarn"
    subheading="Student, 20, BKK"
    followers="120k"
    following="21K"
    projects="100"
    facebook="https://www.facebook.com/"
    instagram="https://www.instagram.com/"
    linkedin="https://www.linkedin.com/"
    />

    </div>

    

</template>

<style scoped></style>
