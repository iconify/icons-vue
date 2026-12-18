<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/m/mtefir0bq.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="mtefir0bq"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="biskit:airplane" /></template>
