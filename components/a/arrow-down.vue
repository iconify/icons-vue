<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/j/j958mwbef.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="j958mwbef"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:arrow-down" /></template>
