<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/n/nv45f6bor.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":500,"height":94.727};
const content = `<path class="nv45f6bor"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="thesvg-color:imax" /></template>
