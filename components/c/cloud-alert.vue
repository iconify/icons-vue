<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/y/y59sq7b4r.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="y59sq7b4r"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:cloud-alert" /></template>
