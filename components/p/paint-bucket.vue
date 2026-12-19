<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/w/ww9rgqbkx.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ww9rgqbkx"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:paint-bucket" /></template>
