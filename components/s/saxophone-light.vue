<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/z/zi78_cbzw.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":256,"height":256};
const content = `<path class="zi78_cbzw"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pullo:saxophone-light" /></template>
