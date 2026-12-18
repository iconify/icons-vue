<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/r/rdi4pi8jo.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="rdi4pi8jo"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:american-football" /></template>
