<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/v/v040uzdad.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="v040uzdad"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:arrow-bracket-left" /></template>
