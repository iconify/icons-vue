<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/y/y_csnk1uo.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="y_csnk1uo"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:5g" /></template>
