<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/r/r5pe9_bwc.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="r5pe9_bwc"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:article-2" /></template>
