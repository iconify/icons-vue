<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/q/q-yv41qjt.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="q-yv41qjt"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:chronusdb" /></template>
