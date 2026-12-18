<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/i/ibm970bdy.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ibm970bdy"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:pin" /></template>
