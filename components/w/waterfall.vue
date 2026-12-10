<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/j/jra7j7b8m.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":256,"height":256};
const content = `<path class="jra7j7b8m"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pullo:waterfall" /></template>
