<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/n/nmsoysb3g.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="nmsoysb3g"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:diagramsnet-logo" /></template>
