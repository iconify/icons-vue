<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/f/frqc3xudu.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="frqc3xudu"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:flash" /></template>
