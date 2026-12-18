<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/s/spa2ybb_g.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<rect class="spa2ybb_g"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:rectangle-vertical" /></template>
