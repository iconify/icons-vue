<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/q/qlen0kbsq.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="qlen0kbsq"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:bike-helmet" /></template>
