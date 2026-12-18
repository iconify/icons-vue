<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/m/miws7v8zr.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="miws7v8zr"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:travel-pillow" /></template>
