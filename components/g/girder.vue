<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/j/jedsmcclg.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="jedsmcclg"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:girder" /></template>
