<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/y/yadd2cbnw.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":256,"height":256};
const content = `<path class="yadd2cbnw"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pullo:gift-card-fill" /></template>
