<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dpmtxog8s.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="dpmtxog8s"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="vadivam:align-horizontal-space-around" /></template>
