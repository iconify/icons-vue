<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/b/bb9bz9b6t.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":256,"height":256};
const content = `<path class="bb9bz9b6t"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pullo:chart-gantt-thin" /></template>
