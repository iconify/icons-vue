<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/z/z2dt4ccwa.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="z2dt4ccwa"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:gap-vert" /></template>
