<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/x/x3r3exl6j.css';
import '../../css/x/x36svw8lp.css';
import '../../css/z/zht3w1lmd.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24.5,"height":22};
const content = `<g class="x3r3exl6j"><path class="x36svw8lp"/><path class="zht3w1lmd"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="thesvg-color:appwrite" /></template>
