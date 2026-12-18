<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/i/i60n4obyl.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="i60n4obyl"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:boolean-union" /></template>
