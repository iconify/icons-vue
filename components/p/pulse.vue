<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/a/ahq5kk-as.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ahq5kk-as"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:pulse" /></template>
