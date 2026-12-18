<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/f/f56jq6bfm.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="f56jq6bfm"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:lock-dollar" /></template>
