<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/z/zmd9icb4o.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="zmd9icb4o"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:ice-skate" /></template>
