<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/m/mebxz5beh.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="mebxz5beh"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:leg" /></template>
