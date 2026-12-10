<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/y/y2ujus60e.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":256,"height":256};
const content = `<path class="y2ujus60e"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pullo:drum-thin" /></template>
