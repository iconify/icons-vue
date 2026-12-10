<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/s/sy0swybqs.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":256,"height":256};
const content = `<path class="sy0swybqs"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pullo:shield-question-bold" /></template>
