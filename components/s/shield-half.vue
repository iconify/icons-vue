<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/y/y4occbcxw.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="y4occbcxw"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:shield-half" /></template>
