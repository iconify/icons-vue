<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dxpgh9bda.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="dxpgh9bda"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="vadivam:stroke-line-join-miter" /></template>
