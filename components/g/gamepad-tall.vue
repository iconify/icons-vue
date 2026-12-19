<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/a/afd-7jrnn.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="afd-7jrnn"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:gamepad-tall" /></template>
