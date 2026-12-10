<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/e/ench7wb9p.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":256,"height":256};
const content = `<path class="ench7wb9p"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pullo:clock-slash-light" /></template>
