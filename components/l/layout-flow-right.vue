<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/o/o_ydp1bjd.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="o_ydp1bjd"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:layout-flow-right" /></template>
