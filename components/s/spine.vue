<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/z/zn1sa2lxi.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="zn1sa2lxi"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:spine" /></template>
