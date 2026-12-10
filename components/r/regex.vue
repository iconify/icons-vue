<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/w/w82pnvb1f.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":256,"height":256};
const content = `<path class="w82pnvb1f"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pullo:regex" /></template>
