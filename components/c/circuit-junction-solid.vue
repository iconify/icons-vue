<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/i/i15lhcbbo.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="i15lhcbbo"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="iconaut:circuit-junction-solid" /></template>
