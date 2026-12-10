<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/p/p551zib2y.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":256,"height":256};
const content = `<path class="p551zib2y"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pullo:clipboard-x-bold" /></template>
