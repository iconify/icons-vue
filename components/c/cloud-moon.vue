<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/l/l37vib7xx.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="l37vib7xx"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:cloud-moon" /></template>
