<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/w/w6p7k4b6b.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="w6p7k4b6b"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:seat-check" /></template>
