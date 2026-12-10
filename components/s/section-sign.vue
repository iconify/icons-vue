<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/d_kctccyc.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":256,"height":256};
const content = `<path class="d_kctccyc"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pullo:section-sign" /></template>
