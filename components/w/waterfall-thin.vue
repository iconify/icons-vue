<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/o/ogsxxp2vx.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":256,"height":256};
const content = `<path class="ogsxxp2vx"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pullo:waterfall-thin" /></template>
