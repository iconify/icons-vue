<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/cdt_ducgs.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="cdt_ducgs"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:pill" /></template>
