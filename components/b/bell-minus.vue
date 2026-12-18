<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/x/xc3mclbtx.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="xc3mclbtx"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:bell-minus" /></template>
