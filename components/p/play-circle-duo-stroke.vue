<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/i/i2x13e2kj.css';
import '../../css/k/km0vy2g4z.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="i2x13e2kj"/><path class="km0vy2g4z"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:play-circle-duo-stroke" /></template>
