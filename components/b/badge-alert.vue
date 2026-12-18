<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/k/kct8r2vcl.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="kct8r2vcl"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:badge-alert" /></template>
