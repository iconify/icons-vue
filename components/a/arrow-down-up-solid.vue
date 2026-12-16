<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/cxcn1v02r.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="cxcn1v02r"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:arrow-down-up-solid" /></template>
