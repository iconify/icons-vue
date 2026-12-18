<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/g/gcx49cb_n.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="gcx49cb_n"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:monitor-download" /></template>
