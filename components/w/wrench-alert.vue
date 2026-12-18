<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/c-n4xqb_r.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="c-n4xqb_r"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:wrench-alert" /></template>
