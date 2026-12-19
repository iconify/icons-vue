<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/cpbi01bac.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="cpbi01bac"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:message-circle-close" /></template>
