<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hh4170bge.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="hh4170bge"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:folder-arrow-right-corner" /></template>
