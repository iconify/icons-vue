<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/i/iojk94hbf.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="iojk94hbf"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:component" /></template>
