<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/q/qtbuhrbbh.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="qtbuhrbbh"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:brush-stroke" /></template>
