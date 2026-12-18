<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/y/yb1b3hllq.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="yb1b3hllq"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:cactus" /></template>
