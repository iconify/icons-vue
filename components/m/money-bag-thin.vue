<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/s/ssffvp7nm.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":256,"height":256};
const content = `<path class="ssffvp7nm"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pullo:money-bag-thin" /></template>
