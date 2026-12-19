<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/a/aoej4vsqw.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="aoej4vsqw"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:refresh-circle-bold" /></template>
