<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/g/gut2ozb0y.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":256,"height":256};
const content = `<path class="gut2ozb0y"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pullo:clipboard-x-light" /></template>
