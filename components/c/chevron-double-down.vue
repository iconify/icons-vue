<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/i/iptc9_bmn.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="iptc9_bmn"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:chevron-double-down" /></template>
