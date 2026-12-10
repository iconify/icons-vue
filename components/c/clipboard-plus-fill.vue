<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/b/b0et5m22f.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":256,"height":256};
const content = `<path class="b0et5m22f"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pullo:clipboard-plus-fill" /></template>
