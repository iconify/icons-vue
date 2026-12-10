<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/x/xr43utaoj.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":256,"height":256};
const content = `<path class="xr43utaoj"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pullo:copy-plus-light" /></template>
