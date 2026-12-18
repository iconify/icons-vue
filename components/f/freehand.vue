<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/l/lwfd6so1j.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="lwfd6so1j"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:freehand" /></template>
