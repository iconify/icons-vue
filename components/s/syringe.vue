<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/o/oa2uwqb1v.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="oa2uwqb1v"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:syringe" /></template>
