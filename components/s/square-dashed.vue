<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/w/wd5a00b5o.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="wd5a00b5o"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kubai-line:square-dashed" /></template>
