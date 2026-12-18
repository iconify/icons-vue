<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/y/yrus4kpdb.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="yrus4kpdb"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:paw-shield" /></template>
