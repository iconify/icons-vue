<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/g/grr92qbhz.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="grr92qbhz"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:bluetooth" /></template>
