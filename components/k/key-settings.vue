<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/l/ljl0n5d7b.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ljl0n5d7b"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:key-settings" /></template>
