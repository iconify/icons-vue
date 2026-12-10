<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/z/z22jl2mrm.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":256,"height":256};
const content = `<path class="z22jl2mrm"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pullo:bookmark-simple-minus-thin" /></template>
