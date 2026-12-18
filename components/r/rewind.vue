<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/x/xke2nwitv.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="xke2nwitv"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:rewind" /></template>
