<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dqi21bcuk.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="dqi21bcuk"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:brackets-audio" /></template>
