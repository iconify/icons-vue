<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/a/aqo779bzy.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":256,"height":256};
const content = `<path class="aqo779bzy"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pullo:gift-card" /></template>
