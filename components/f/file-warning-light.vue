<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/n/niy1fvvzf.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":256,"height":256};
const content = `<path class="niy1fvvzf"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pullo:file-warning-light" /></template>
