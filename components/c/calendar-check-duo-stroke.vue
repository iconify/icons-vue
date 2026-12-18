<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/o/o72yvpbke.css';
import '../../css/m/m5pz3y6hx.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="o72yvpbke"/><path class="m5pz3y6hx"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:calendar-check-duo-stroke" /></template>
