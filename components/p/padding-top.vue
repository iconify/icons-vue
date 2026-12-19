<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/n/nz33jp-qo.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="nz33jp-qo"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:padding-top" /></template>
