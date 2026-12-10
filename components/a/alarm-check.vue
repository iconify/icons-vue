<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/f/fgwpx-n-w.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":256,"height":256};
const content = `<path class="fgwpx-n-w"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pullo:alarm-check" /></template>
