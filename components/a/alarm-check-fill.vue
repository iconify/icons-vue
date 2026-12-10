<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/cjagcdc1q.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":256,"height":256};
const content = `<path class="cjagcdc1q"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pullo:alarm-check-fill" /></template>
