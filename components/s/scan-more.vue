<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/x/xseu139-o.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="xseu139-o"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:scan-more" /></template>
