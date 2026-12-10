<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/j/jphqdfj5r.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":256,"height":256};
const content = `<path class="jphqdfj5r"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pullo:sundial-fill" /></template>
