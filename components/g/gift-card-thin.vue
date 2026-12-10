<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/o/o18lb3_yo.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":256,"height":256};
const content = `<path class="o18lb3_yo"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pullo:gift-card-thin" /></template>
