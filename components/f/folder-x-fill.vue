<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/g/gxm_q6b2j.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":256,"height":256};
const content = `<path class="gxm_q6b2j"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pullo:folder-x-fill" /></template>
