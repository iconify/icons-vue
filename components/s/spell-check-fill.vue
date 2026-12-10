<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/d1x7h-dtv.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":256,"height":256};
const content = `<path class="d1x7h-dtv"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pullo:spell-check-fill" /></template>
