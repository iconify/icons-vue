<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/b/bp_v5z8lr.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":256,"height":256};
const content = `<path class="bp_v5z8lr"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pullo:copy-plus-fill" /></template>
