<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/n/n3rgcpbfw.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="n3rgcpbfw"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:char-letter-k" /></template>
