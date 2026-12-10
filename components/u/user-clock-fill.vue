<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/k/kftnwrdfr.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":256,"height":256};
const content = `<path class="kftnwrdfr"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pullo:user-clock-fill" /></template>
