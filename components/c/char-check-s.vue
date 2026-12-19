<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/p/p2x906bqv.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="p2x906bqv"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:char-check-s" /></template>
