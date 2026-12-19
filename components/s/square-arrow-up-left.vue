<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/w/w1fieywkb.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="w1fieywkb"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:square-arrow-up-left" /></template>
