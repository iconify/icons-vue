<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/a/ax5l31pft.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ax5l31pft"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:briefcase-x" /></template>
