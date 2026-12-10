<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/s/soyhz39wq.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":256,"height":256};
const content = `<path class="soyhz39wq"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pullo:section-sign-fill" /></template>
