<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/s/ssp7_rbfd.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":256,"height":256};
const content = `<path class="ssp7_rbfd"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pullo:waterfall-light" /></template>
