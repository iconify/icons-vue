<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/s/s60zj56bc.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":256,"height":256};
const content = `<path class="s60zj56bc"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pullo:sundial-light" /></template>
