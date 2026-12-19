<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/p/pyv2_u-6m.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="pyv2_u-6m"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:package-4" /></template>
