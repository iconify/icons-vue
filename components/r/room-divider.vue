<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/b/bpethob9p.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="bpethob9p"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:room-divider" /></template>
