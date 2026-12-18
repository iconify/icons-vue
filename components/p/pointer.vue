<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/a/aw0zt8bck.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="aw0zt8bck"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:pointer" /></template>
