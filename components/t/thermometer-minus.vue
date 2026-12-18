<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/k/k--zx2bge.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="k--zx2bge"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:thermometer-minus" /></template>
