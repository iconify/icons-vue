<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/o/opa8w6h1o.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":256,"height":256};
const content = `<path class="opa8w6h1o"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pullo:regex-bold" /></template>
