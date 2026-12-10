<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/g/g_jlfq2km.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":256,"height":256};
const content = `<path class="g_jlfq2km"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pullo:trash-arrow-up-thin" /></template>
