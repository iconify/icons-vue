<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/cpg1m2bwx.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="cpg1m2bwx"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:server-arrow-down" /></template>
