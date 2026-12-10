<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/k/kw9w63zrf.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":256,"height":256};
const content = `<path class="kw9w63zrf"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pullo:replace-thin" /></template>
