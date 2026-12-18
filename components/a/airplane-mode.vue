<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/a/arhly_dqo.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="arhly_dqo"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:airplane-mode" /></template>
