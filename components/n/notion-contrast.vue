<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/y/yu8bmt75o.css';
import '../../css/l/lktufvb-h.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="yu8bmt75o"/><path class="lktufvb-h"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:notion-contrast" /></template>
