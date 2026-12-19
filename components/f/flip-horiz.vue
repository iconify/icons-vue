<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/q/qcrsp0bxc.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="qcrsp0bxc"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:flip-horiz" /></template>
