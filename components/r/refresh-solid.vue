<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/p/p5r1n0bod.css';
import '../../css/r/r3r9__2ed.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="p5r1n0bod"/><path class="r3r9__2ed"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:refresh-solid" /></template>
