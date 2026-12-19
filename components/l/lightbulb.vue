<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/q/qj4q8bgof.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="qj4q8bgof"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:lightbulb" /></template>
