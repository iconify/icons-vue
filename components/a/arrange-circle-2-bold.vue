<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/v/vwsa2hk_r.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="vwsa2hk_r"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:arrange-circle-2-bold" /></template>
