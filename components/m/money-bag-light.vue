<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/m/m8air9bck.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":256,"height":256};
const content = `<path class="m8air9bck"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pullo:money-bag-light" /></template>
