<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/p/pwcx8ro2y.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":256,"height":256};
const content = `<path class="pwcx8ro2y"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pullo:waterfall-bold" /></template>
