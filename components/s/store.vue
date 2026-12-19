<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/r/r1muxdbmh.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="r1muxdbmh"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="siunta:store" /></template>
