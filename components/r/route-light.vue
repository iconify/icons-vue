<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/g/gt7-f9bfx.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":256,"height":256};
const content = `<path class="gt7-f9bfx"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pullo:route-light" /></template>
