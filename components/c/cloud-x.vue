<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/p/pn1lklhyg.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="pn1lklhyg"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:cloud-x" /></template>
