<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/f/fag-5_bsb.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":256,"height":256};
const content = `<path class="fag-5_bsb"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pullo:folder-arrow-down-bold" /></template>
