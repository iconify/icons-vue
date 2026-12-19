<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/s/s793eqbam.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="s793eqbam"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:bowl-soup" /></template>
