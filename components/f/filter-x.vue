<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/k/k79h7hbqa.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="k79h7hbqa"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:filter-x" /></template>
