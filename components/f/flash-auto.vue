<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/o/o_rgk2b1n.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="o_rgk2b1n"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:flash-auto" /></template>
