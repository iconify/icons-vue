<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/m/mc5oh6egm.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":256,"height":256};
const content = `<path class="mc5oh6egm"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pullo:funnel-plus-bold" /></template>
