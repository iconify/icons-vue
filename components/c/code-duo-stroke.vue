<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/u/uk24mfbuz.css';
import '../../css/x/xnhd3qfhr.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="uk24mfbuz"/><path class="xnhd3qfhr"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:code-duo-stroke" /></template>
