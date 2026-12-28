<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/y/yb2p259nn.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="yb2p259nn"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="vadivam:plug" /></template>
