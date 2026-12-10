<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/l/lfdpl5t9g.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":256,"height":256};
const content = `<path class="lfdpl5t9g"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pullo:maracas-bold" /></template>
