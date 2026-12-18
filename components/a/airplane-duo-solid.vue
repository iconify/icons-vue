<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/y/yyz697bhk.css';
import '../../css/q/q11021bio.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path clip-rule="evenodd" class="yyz697bhk"/><path clip-rule="evenodd" class="q11021bio"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:airplane-duo-solid" /></template>
