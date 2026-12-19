<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/l/lmrg05rxt.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="lmrg05rxt"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:circle-chevron-down-right-up-left" /></template>
