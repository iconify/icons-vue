<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/w/wfg_i1bbc.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="wfg_i1bbc"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="vadivam:book" /></template>
