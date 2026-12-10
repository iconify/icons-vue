<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/th1cvgb9x.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":256,"height":256};
const content = `<path class="th1cvgb9x"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pullo:clock-warning-thin" /></template>
