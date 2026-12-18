<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/w/wo-z8e38y.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="wo-z8e38y"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:pointer-hand" /></template>
