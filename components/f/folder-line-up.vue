<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hwhwd3blb.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="hwhwd3blb"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:folder-line-up" /></template>
