<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/a/a45r-ubcm.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":256,"height":256};
const content = `<path class="a45r-ubcm"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pullo:replace" /></template>
