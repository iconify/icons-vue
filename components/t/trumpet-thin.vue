<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/tc8qes9ka.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":256,"height":256};
const content = `<path class="tc8qes9ka"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pullo:trumpet-thin" /></template>
