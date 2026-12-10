<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/m/mt6noub5x.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":256,"height":256};
const content = `<path class="mt6noub5x"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pullo:saxophone-bold" /></template>
