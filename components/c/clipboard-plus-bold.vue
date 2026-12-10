<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/o/oshzidbse.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":256,"height":256};
const content = `<path class="oshzidbse"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pullo:clipboard-plus-bold" /></template>
