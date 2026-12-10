<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/u/uv-7xmbmt.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":256,"height":256};
const content = `<path class="uv-7xmbmt"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pullo:sun-moon-thin" /></template>
