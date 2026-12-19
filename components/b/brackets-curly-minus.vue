<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/u/u5m1r3tbm.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="u5m1r3tbm"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:brackets-curly-minus" /></template>
