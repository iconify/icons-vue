<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/g/gnilhcc3r.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":256,"height":256};
const content = `<path class="gnilhcc3r"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pullo:file-pencil-light" /></template>
