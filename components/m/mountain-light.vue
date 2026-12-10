<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/q/qqv2xvb_c.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":256,"height":256};
const content = `<path class="qqv2xvb_c"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pullo:mountain-light" /></template>
