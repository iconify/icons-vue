<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/l/lwiun7n-m.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":256,"height":256};
const content = `<path class="lwiun7n-m"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pullo:file-pencil-bold" /></template>
