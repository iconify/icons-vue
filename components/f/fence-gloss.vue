<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/f/f8vns12sy.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="f8vns12sy wm-k"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:fence-gloss" /></template>
