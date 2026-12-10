<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/a/ai028tbda.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":256,"height":256};
const content = `<path class="ai028tbda"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pullo:file-warning-fill" /></template>
