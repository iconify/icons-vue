<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/z/zwb56acat.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="zwb56acat"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:ship" /></template>
