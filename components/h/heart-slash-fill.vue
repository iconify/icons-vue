<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/g/gzth61b5y.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":256,"height":256};
const content = `<path class="gzth61b5y"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pullo:heart-slash-fill" /></template>
