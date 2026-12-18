<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/l/leud520lu.css';
import '../../css/k/kx3o2ybll.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="leud520lu"/><path class="kx3o2ybll"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:google-duo-stroke" /></template>
