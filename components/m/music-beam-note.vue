<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/ty_n2rkwm.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ty_n2rkwm"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:music-beam-note" /></template>
