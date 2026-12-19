<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/i/i8m1jtrrw.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="i8m1jtrrw"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:circle-pen" /></template>
