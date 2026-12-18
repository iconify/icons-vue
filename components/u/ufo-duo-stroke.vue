<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/s/sh3e3bcew.css';
import '../../css/q/qj0uadb9r.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="sh3e3bcew"/><path class="qj0uadb9r"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:ufo-duo-stroke" /></template>
