<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/x/xoydju76y.css';
import '../../css/k/knuav3b3a.css';
import '../../css/e/e2ykreb0n.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="xoydju76y"/><path class="knuav3b3a"/><path class="e2ykreb0n"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:filter-vertical-duo-solid" /></template>
