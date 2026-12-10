<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/cl09czbno.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":256,"height":256};
const content = `<path class="cl09czbno"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pullo:clock-x-thin" /></template>
