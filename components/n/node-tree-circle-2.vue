<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/v/vyk_stdjn.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="vyk_stdjn"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:node-tree-circle-2" /></template>
