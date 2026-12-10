<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/u/uinjm7b-q.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":256,"height":256};
const content = `<path class="uinjm7b-q"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pullo:copy-plus" /></template>
