<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/m/micxup-dl.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":256,"height":256};
const content = `<path class="micxup-dl"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pullo:sun-moon-light" /></template>
