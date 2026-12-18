<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/f/f_0896r2d.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="f_0896r2d"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:heart-solid" /></template>
