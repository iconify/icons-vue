<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/v/v5mkl8bao.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":256,"height":256};
const content = `<path class="v5mkl8bao"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pullo:accordion-bold" /></template>
