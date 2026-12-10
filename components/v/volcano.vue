<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/a/awynv3b7x.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":256,"height":256};
const content = `<path class="awynv3b7x"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pullo:volcano" /></template>
