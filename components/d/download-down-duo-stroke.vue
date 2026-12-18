<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/v/v0aicgbdr.css';
import '../../css/p/p32r-qhzo.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="v0aicgbdr"/><path class="p32r-qhzo"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:download-down-duo-stroke" /></template>
