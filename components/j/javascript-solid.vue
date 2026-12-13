<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/m/mzxenwbyh.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="mzxenwbyh"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="iconaut:javascript-solid" /></template>
