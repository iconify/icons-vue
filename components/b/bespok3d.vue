<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/e/e-hxypt3z.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="e-hxypt3z"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="cbi:bespok3d" /></template>
