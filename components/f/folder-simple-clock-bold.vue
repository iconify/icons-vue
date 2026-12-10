<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/u/uu2qpbkpt.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":256,"height":256};
const content = `<path class="uu2qpbkpt"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pullo:folder-simple-clock-bold" /></template>
