<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/l/lj9cul0xg.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="lj9cul0xg"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:chart-boxplot" /></template>
