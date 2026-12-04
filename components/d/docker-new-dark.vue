<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/j/jcx3lscph.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":1252,"height":757.78};
const content = `<path class="jcx3lscph"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="thesvg-color:docker-new-dark" /></template>
