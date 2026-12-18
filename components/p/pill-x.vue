<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/cf3-lcbpd.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="cf3-lcbpd"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:pill-x" /></template>
