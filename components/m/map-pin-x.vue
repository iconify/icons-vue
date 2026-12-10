<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/cr5yk9bsh.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":256,"height":256};
const content = `<path class="cr5yk9bsh"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pullo:map-pin-x" /></template>
