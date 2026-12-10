<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/k/kyu37td2s.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":256,"height":256};
const content = `<path class="kyu37td2s"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pullo:funnel-plus" /></template>
