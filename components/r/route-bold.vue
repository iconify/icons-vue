<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/i/i5yb50k-z.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":256,"height":256};
const content = `<path class="i5yb50k-z"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pullo:route-bold" /></template>
