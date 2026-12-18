<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/p/pynf0m-il.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="pynf0m-il"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:triangle-down" /></template>
