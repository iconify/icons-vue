<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/j/jolq3zbjp.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path clip-rule="evenodd" class="jolq3zbjp"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:car-front-view-solid" /></template>
