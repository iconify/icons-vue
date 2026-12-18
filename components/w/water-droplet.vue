<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/k/km4oi30db.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="km4oi30db"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:water-droplet" /></template>
