<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/k/kcea8wybb.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="kcea8wybb"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:home-door" /></template>
